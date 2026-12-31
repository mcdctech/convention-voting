<script setup lang="ts">
import { ref, computed, onMounted } from "vue";
import { useRouter } from "vue-router";
import { getFullQuorumReport } from "../../services/api";
import type { FullQuorumReport } from "@mcdc-convention-voting/shared";

const props = defineProps<{
	id: string;
}>();

const router = useRouter();

// Constants
const DECIMAL_RADIX = 10;
const PERCENTAGE_PRECISION = 1;
const ZERO_COUNT = 0;
const ROW_NUMBER_OFFSET = 1;

const report = ref<FullQuorumReport | null>(null);
const loading = ref(false);
const error = ref<string | null>(null);

// Collapsible section states (collapsed by default)
const showCountedVoters = ref(false);
const showAdditionalVoters = ref(false);

const formattedReportDate = computed(() => {
	if (report.value === null) return "";
	return new Date(report.value.reportGeneratedAt).toLocaleString();
});

const formattedQuorumCalledAt = computed(() => {
	if (report.value?.quorumCalledAt === null) return "Not yet called";
	return new Date(report.value.quorumCalledAt).toLocaleString();
});

const formattedPercentage = computed(() => {
	if (report.value === null) return "0";
	return report.value.quorumPercentage.toFixed(PERCENTAGE_PRECISION);
});

async function loadReport(): Promise<void> {
	const meetingId = Number.parseInt(props.id, DECIMAL_RADIX);
	if (Number.isNaN(meetingId)) {
		error.value = "Invalid meeting ID";
		return;
	}

	loading.value = true;
	error.value = null;

	try {
		const response = await getFullQuorumReport(meetingId);
		if (response.data !== undefined) {
			report.value = response.data;
		}
	} catch (err) {
		error.value =
			err instanceof Error ? err.message : "Failed to load quorum report";
	} finally {
		loading.value = false;
	}
}

function formatTime(date: Date): string {
	return new Date(date).toLocaleTimeString([], {
		hour: "2-digit",
		minute: "2-digit",
	});
}

function goBack(): void {
	void router.push("/admin/meetings");
}

function handlePrint(): void {
	window.print();
}

onMounted(() => {
	void loadReport();
});
</script>

<template>
	<div class="quorum-report-page">
		<!-- Screen-only controls -->
		<div class="screen-controls no-print">
			<button class="btn btn-secondary" @click="goBack">
				&larr; Back to Meetings
			</button>
			<button class="btn btn-primary" @click="handlePrint">Print / PDF</button>
		</div>

		<div v-if="loading" class="loading">Loading report...</div>

		<div v-else-if="error" class="error">{{ error }}</div>

		<div v-else-if="report" class="report-container">
			<!-- Report Header -->
			<div class="report-header">
				<h1>QUORUM REPORT</h1>
				<div class="header-details">
					<div class="header-row">
						<span class="label">Meeting:</span>
						<span class="value">{{ report.meetingName }}</span>
					</div>
					<div class="header-row">
						<span class="label">Quorum Pool:</span>
						<span class="value">{{ report.quorumPoolName }}</span>
					</div>
					<div class="header-row">
						<span class="label">Report Generated:</span>
						<span class="value">{{ formattedReportDate }}</span>
					</div>
				</div>
			</div>

			<!-- Quorum Status Section -->
			<div class="report-section">
				<h2>QUORUM STATUS</h2>
				<div class="status-grid">
					<div class="status-row">
						<span class="label">Quorum Called At:</span>
						<span class="value">{{ formattedQuorumCalledAt }}</span>
					</div>
					<div class="status-row">
						<span class="label">Total Eligible Voters:</span>
						<span class="value">{{ report.totalEligibleVoters }}</span>
					</div>
					<div class="status-row">
						<span class="label">Required for Quorum:</span>
						<span class="value">
							{{ report.votersNeededForQuorum }} ({{ formattedPercentage }}%)
						</span>
					</div>
					<div class="status-row">
						<span class="label">Voters Present at Call:</span>
						<span class="value">{{ report.countedForQuorumCount }}</span>
					</div>
					<div class="status-row status-result">
						<span class="label">Status:</span>
						<span v-if="report.quorumCalledAt === null" class="value pending">
							Quorum not yet called
						</span>
						<span v-else-if="report.hasQuorum" class="value achieved">
							QUORUM ACHIEVED
						</span>
						<span v-else class="value not-achieved">QUORUM NOT ACHIEVED</span>
					</div>
				</div>
			</div>

			<!-- Voters Counted for Quorum Section -->
			<div class="report-section collapsible">
				<div
					class="section-header"
					role="button"
					tabindex="0"
					@click="showCountedVoters = !showCountedVoters"
					@keydown.enter="showCountedVoters = !showCountedVoters"
					@keydown.space.prevent="showCountedVoters = !showCountedVoters"
				>
					<h2>
						VOTERS COUNTED FOR QUORUM ({{ report.countedForQuorumCount }})
					</h2>
					<span class="toggle-arrow">{{ showCountedVoters ? "▼" : "▲" }}</span>
				</div>
				<div v-if="showCountedVoters" class="section-content">
					<table
						v-if="report.votersCountedForQuorum.length > ZERO_COUNT"
						class="voter-table"
					>
						<thead>
							<tr>
								<th class="col-num">#</th>
								<th class="col-voter-id">Voter ID</th>
								<th class="col-name">Name</th>
								<th class="col-time">Checked In</th>
							</tr>
						</thead>
						<tbody>
							<tr
								v-for="(voter, index) in report.votersCountedForQuorum"
								:key="voter.userId"
							>
								<td class="col-num">{{ index + ROW_NUMBER_OFFSET }}</td>
								<td class="col-voter-id">{{ voter.voterId ?? "—" }}</td>
								<td class="col-name">
									{{ voter.lastName }}, {{ voter.firstName }}
								</td>
								<td class="col-time">{{ formatTime(voter.checkedInAt) }}</td>
							</tr>
						</tbody>
					</table>
					<p v-else class="no-data">No voters counted for quorum.</p>
				</div>
			</div>

			<!-- Additional Voters Section -->
			<div
				v-if="report.quorumCalledAt !== null"
				class="report-section collapsible"
			>
				<div
					class="section-header"
					role="button"
					tabindex="0"
					@click="showAdditionalVoters = !showAdditionalVoters"
					@keydown.enter="showAdditionalVoters = !showAdditionalVoters"
					@keydown.space.prevent="showAdditionalVoters = !showAdditionalVoters"
				>
					<h2>
						ADDITIONAL VOTERS (Joined After Quorum Called) ({{
							report.joinedAfterQuorumCount
						}})
					</h2>
					<span class="toggle-arrow">{{
						showAdditionalVoters ? "▼" : "▲"
					}}</span>
				</div>
				<div v-if="showAdditionalVoters" class="section-content">
					<table
						v-if="report.votersJoinedAfterQuorum.length > ZERO_COUNT"
						class="voter-table"
					>
						<thead>
							<tr>
								<th class="col-num">#</th>
								<th class="col-voter-id">Voter ID</th>
								<th class="col-name">Name</th>
								<th class="col-time">Joined At</th>
							</tr>
						</thead>
						<tbody>
							<tr
								v-for="(voter, index) in report.votersJoinedAfterQuorum"
								:key="voter.userId"
							>
								<td class="col-num">{{ index + ROW_NUMBER_OFFSET }}</td>
								<td class="col-voter-id">{{ voter.voterId ?? "—" }}</td>
								<td class="col-name">
									{{ voter.lastName }}, {{ voter.firstName }}
								</td>
								<td class="col-time">{{ formatTime(voter.checkedInAt) }}</td>
							</tr>
						</tbody>
					</table>
					<p v-else class="no-data">
						No additional voters joined after quorum was called.
					</p>
				</div>
			</div>

			<!-- Summary Section -->
			<div class="report-section summary-section">
				<h2>SUMMARY</h2>
				<div class="summary-grid">
					<div class="summary-row">
						<span class="label">Voters Counted for Quorum:</span>
						<span class="value">{{ report.countedForQuorumCount }}</span>
					</div>
					<div class="summary-row">
						<span class="label">Additional Voters:</span>
						<span class="value">{{ report.joinedAfterQuorumCount }}</span>
					</div>
					<div class="summary-row total-row">
						<span class="label">TOTAL VOTERS PRESENT:</span>
						<span class="value">{{ report.totalVotersPresent }}</span>
					</div>
				</div>
			</div>
		</div>
	</div>
</template>

<style scoped>
.quorum-report-page {
	max-width: 900px;
	margin: 0 auto;
	padding: 1rem;
}

.screen-controls {
	display: flex;
	justify-content: space-between;
	margin-bottom: 1.5rem;
}

.loading,
.error {
	text-align: center;
	padding: 2rem;
}

.error {
	color: #c00;
}

/* Report Container */
.report-container {
	background: #fff;
	border: 2px solid #333;
	font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
}

/* Report Header */
.report-header {
	background: #f5f5f5;
	border-bottom: 2px solid #333;
	padding: 1.5rem;
	text-align: center;
}

.report-header h1 {
	margin: 0 0 1rem 0;
	font-size: 1.75rem;
	font-weight: 700;
	color: #000;
	letter-spacing: 0.05em;
}

.header-details {
	text-align: left;
	max-width: 500px;
	margin: 0 auto;
}

.header-row {
	display: flex;
	margin: 0.25rem 0;
}

.header-row .label {
	font-weight: 600;
	width: 140px;
	color: #333;
}

.header-row .value {
	color: #000;
}

/* Report Sections */
.report-section {
	border-bottom: 1px solid #ccc;
	padding: 1rem 1.5rem;
}

.report-section:last-child {
	border-bottom: none;
}

.report-section h2 {
	margin: 0 0 1rem 0;
	font-size: 1rem;
	font-weight: 700;
	color: #000;
	letter-spacing: 0.03em;
}

/* Collapsible Sections */
.collapsible .section-header {
	display: flex;
	justify-content: space-between;
	align-items: center;
	cursor: pointer;
	user-select: none;
}

.collapsible .section-header:hover {
	background: #f9f9f9;
	margin: -0.5rem -1.5rem;
	padding: 0.5rem 1.5rem;
}

.collapsible .section-header h2 {
	margin: 0;
}

.toggle-arrow {
	font-size: 1rem;
	color: #666;
	padding: 0.25rem 0.5rem;
}

.section-content {
	margin-top: 1rem;
}

/* Status Grid */
.status-grid {
	display: grid;
	gap: 0.5rem;
}

.status-row {
	display: flex;
}

.status-row .label {
	font-weight: 500;
	width: 200px;
	color: #333;
}

.status-row .value {
	color: #000;
}

.status-result .value {
	font-weight: 700;
}

.status-result .achieved {
	color: #000;
}

.status-result .not-achieved {
	color: #333;
}

.status-result .pending {
	color: #666;
	font-style: italic;
}

/* Voter Table */
.voter-table {
	width: 100%;
	border-collapse: collapse;
	font-size: 0.875rem;
}

.voter-table th,
.voter-table td {
	padding: 0.5rem;
	text-align: left;
	border-bottom: 1px solid #ddd;
}

.voter-table th {
	background: #f0f0f0;
	font-weight: 600;
	color: #333;
}

.col-num {
	width: 50px;
	text-align: center;
}

.col-voter-id {
	width: 120px;
}

.col-name {
	flex: 1;
}

.col-time {
	width: 100px;
}

.no-data {
	color: #666;
	font-style: italic;
	margin: 0;
}

/* Summary Section */
.summary-section {
	background: #f5f5f5;
}

.summary-grid {
	display: grid;
	gap: 0.5rem;
}

.summary-row {
	display: flex;
}

.summary-row .label {
	font-weight: 500;
	width: 250px;
	color: #333;
}

.summary-row .value {
	color: #000;
	font-weight: 500;
}

.total-row {
	border-top: 2px solid #333;
	padding-top: 0.5rem;
	margin-top: 0.25rem;
}

.total-row .label,
.total-row .value {
	font-weight: 700;
	font-size: 1.1rem;
}

/* Buttons */
.btn {
	padding: 0.5rem 1rem;
	border: none;
	border-radius: 4px;
	cursor: pointer;
	font-size: 0.875rem;
	font-weight: 500;
}

.btn-primary {
	background: #333;
	color: #fff;
}

.btn-primary:hover {
	background: #555;
}

.btn-secondary {
	background: #e0e0e0;
	color: #333;
}

.btn-secondary:hover {
	background: #ccc;
}

/* Print Styles */
@media print {
	.no-print {
		display: none !important;
	}

	.quorum-report-page {
		max-width: none;
		padding: 0;
	}

	.report-container {
		border: 1px solid #000;
	}

	.report-section {
		page-break-inside: avoid;
	}

	.section-content {
		display: block !important;
		visibility: visible !important;
	}

	.voter-table {
		display: table !important;
		visibility: visible !important;
		font-size: 10pt;
	}

	.collapsible .section-header {
		cursor: default;
	}

	.collapsible .section-header:hover {
		background: transparent;
		margin: 0;
		padding: 0;
	}

	.toggle-arrow {
		display: none;
	}
}
</style>
