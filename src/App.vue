<template>
  <AdminLayout>

  <div class="container mx-auto px-4 py-10 space-y-10">
    <!-- cards -->
    <div class="grid md:grid-cols-3 lg:grid-cols-4 gap-6">
      <DashboardCard title="Total Projects" :value="projects.length" color="bg-blue-500" />
      <DashboardCard title="Uncompleted Projects" :value="uncompletedProjectsCount" color="bg-yellow-500" />
      <DashboardCard title="Total Needed Fund" :value="'$' + totalNeededFund" color="bg-purple-500" />
      <DashboardCard title="Total Received Funds" :value="'$' + totalReceivedFunds" color="bg-green-500" />
      <DashboardCard title="Total Donations (All)" :value="'$' + totalAllDonations" color="bg-teal-500" />
      <DashboardCard title="Total Expenses" :value="'$' + totalExpenses" color="bg-red-500" />
      <DashboardCard title="Needed After Donations" :value="'$' + neededAfterDonations" color="bg-pink-500" />
      <DashboardCard title="Remaining Non-Spent Funds" :value="'$' + remainingNonSpentFunds" color="bg-indigo-500" />
    </div>

    <!-- projects -->
    <DashboardTable
      title="Projects Overview"
      :headers="['Name', 'Needed', 'Received', 'Expenses', 'Remaining']"
      :rows="projects.map(p => [
        p.name,
        '$' + (p.neededFund || 0),
        '$' + (p.fundsReceived || 0),
        '$' + (p.expenses || 0),
        '$' + getRemaining(p)
      ])"
    />

    <!-- donations -->
    <DashboardTable
      title="All Donations"
      :headers="['Donor', 'Amount', 'Project', 'Date']"
      :rows="donations.map(d => [
        d.donorName,
        '$' + d.amount,
        getProjectName(d.projectId) || 'General Donation',
        new Date(d.date).toLocaleDateString()
      ])"
    />

    <!-- expenses -->
    <DashboardTable
      title="All Expenses"
      :headers="['Project', 'Description', 'Amount', 'Date']"
      :rows="expenses.map(e => [
        getProjectName(e.projectId),
        e.description,
        '$' + e.amount,
        new Date(e.date).toLocaleDateString()
      ])"
    />
  </div>
</AdminLayout>
</template>

<script setup>
import { ref, computed, onMounted } from "vue";
import AdminLayout from "./components/AdminLayout.vue";
import DashboardCard from "./components/DashboardCard.vue";
import DashboardTable from "./components/DashboardTable.vue";

const projects = ref([]);
const donations = ref([]);
const expenses = ref([]);

onMounted(() => {
  const storedProjects = localStorage.getItem("projects");
  const storedDonations = localStorage.getItem("donations");
  const storedExpenses = localStorage.getItem("expenses");

  projects.value = storedProjects ? JSON.parse(storedProjects) : [
    { id: 1, name: "Water Well Project", neededFund: 5000, fundsReceived: 2000, expenses: 800 },
    { id: 2, name: "School Renovation", neededFund: 10000, fundsReceived: 6000, expenses: 3000 },
    { id: 3, name: "Medical Aid", neededFund: 8000, fundsReceived: 4000, expenses: 1500 }
  ];

  donations.value = storedDonations ? JSON.parse(storedDonations) : [
    { id: 1, donorName: "John Doe", amount: 500, projectId: 1, date: new Date().toISOString() },
    { id: 2, donorName: "Sarah Smith", amount: 1500, projectId: null, date: new Date().toISOString() },
    { id: 3, donorName: "Ali Ahmed", amount: 1000, projectId: 2, date: new Date().toISOString() }
  ];

  expenses.value = storedExpenses ? JSON.parse(storedExpenses) : [
    { id: 1, projectId: 1, description: "Pump Installation", amount: 300, date: new Date().toISOString() },
    { id: 2, projectId: 2, description: "Construction Materials", amount: 2000, date: new Date().toISOString() },
    { id: 3, projectId: 3, description: "Medicines Purchase", amount: 500, date: new Date().toISOString() }
  ];
});


const totalNeededFund = computed(() =>
  projects.value.reduce((sum, p) => sum + (p.neededFund || 0), 0)
);
const totalReceivedFunds = computed(() =>
  projects.value.reduce((sum, p) => sum + (p.fundsReceived || 0), 0)
);
const totalExpenses = computed(() =>
  expenses.value.reduce((sum, e) => sum + (e.amount || 0), 0)
);
const uncompletedProjectsCount = computed(() =>
  projects.value.filter((p) => (p.fundsReceived || 0) !== (p.expenses || 0)).length
);
const neededAfterDonations = computed(
  () => totalNeededFund.value - totalReceivedFunds.value
);
const remainingNonSpentFunds = computed(
  () => totalReceivedFunds.value - totalExpenses.value
);
const totalAllDonations = computed(() =>
  donations.value.reduce((sum, d) => sum + (d.amount || 0), 0)
);

const getRemaining = (p) =>
  Math.max((p.neededFund || 0) - (p.expenses || 0), 0);
const getProjectName = (id) => {
  const project = projects.value.find((p) => p.id === id);
  return project ? project.name : null;
};
</script>
