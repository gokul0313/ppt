<template>
  <v-app>
    <!-- Drawer -->
    <v-navigation-drawer app v-model="drawer" clipped>
      <v-list dense>
        <v-list-item link @click="$router.push('/admin-dashboard')">
          <v-list-item-title>Admin Dashboard</v-list-item-title>
        </v-list-item>
        <v-list-item link @click="$router.push('/user-management')">
          <v-list-item-title>User Management</v-list-item-title>
        </v-list-item>
        <v-list-item link @click="$router.push('/billing')">
          <v-list-item-title>Billing</v-list-item-title>
        </v-list-item>
      </v-list>
    </v-navigation-drawer>

    <v-app-bar app clipped-left color="indigo" dark>
      <v-app-bar-nav-icon @click="drawer = !drawer" />
      <v-toolbar-title>Admin Dashboard</v-toolbar-title>
    </v-app-bar>

    <v-main>
      <v-container>
        <!-- Filters -->
        <v-card class="pa-4 mb-6">
          <v-card-title>
            Filters
            <v-spacer />
            <v-menu v-model="fromMenu" :close-on-content-click="false" offset-y>
              <template v-slot:activator="{ on, attrs }">
                <v-text-field
                  v-model="fromDate"
                  label="From Date"
                  prepend-icon="mdi-calendar"
                  readonly
                  dense
                  outlined
                  v-bind="attrs"
                  v-on="on"
                />
              </template>
              <v-date-picker v-model="fromDate" @input="fromMenu = false" />
            </v-menu>

            <v-menu v-model="toMenu" :close-on-content-click="false" offset-y>
              <template v-slot:activator="{ on, attrs }">
                <v-text-field
                  v-model="toDate"
                  label="To Date"
                  prepend-icon="mdi-calendar"
                  readonly
                  dense
                  outlined
                  v-bind="attrs"
                  v-on="on"
                />
              </template>
              <v-date-picker v-model="toDate" @input="toMenu = false" />
            </v-menu>
            <v-btn color="primary" class="ml-2" @click="applyFilter"
              >Apply</v-btn
            >
          </v-card-title>
        </v-card>

        <!-- Charts -->
        <v-row>
          <v-col cols="12" md="6">
            <v-card class="pa-4">
              <v-card-title>Transaction History</v-card-title>
              <canvas id="transactionChart"></canvas>
            </v-card>
          </v-col>
          <v-col cols="12" md="6">
            <v-card class="pa-4">
              <v-card-title>User Counts</v-card-title>
              <canvas id="userChart"></canvas>
            </v-card>
          </v-col>
        </v-row>
      </v-container>
    </v-main>
  </v-app>
</template>

<script>
import Chart from "chart.js";

export default {
  name: "AdminDashboard",
  data() {
    return {
      drawer: false,
      fromDate: null,
      toDate: null,
      fromMenu: false,
      toMenu: false,
      transactionChart: null,
      userChart: null,
    };
  },
  mounted() {
    this.renderCharts();
  },
  methods: {
    renderCharts() {
      // Transaction Chart
      const ctx1 = document.getElementById("transactionChart");
      this.transactionChart = new Chart(ctx1, {
        type: "bar",
        data: {
          labels: ["Day 1", "Day 2", "Day 3", "Day 4"],
          datasets: [
            {
              label: "Trade to User (Withdraw)",
              data: [500, 700, 400, 600],
              backgroundColor: "red",
            },
            {
              label: "User to Trade (Add Fund)",
              data: [1000, 800, 1200, 900],
              backgroundColor: "green",
            },
          ],
        },
      });

      // User Chart
      const ctx2 = document.getElementById("userChart");
      this.userChart = new Chart(ctx2, {
        type: "pie",
        data: {
          labels: ["New Users", "Old Users", "Rejected", "Pending"],
          datasets: [
            {
              data: [20, 35, 5, 10],
              backgroundColor: ["blue", "orange", "red", "grey"],
            },
          ],
        },
      });
    },
    applyFilter() {
      // Here you can refresh data from API using fromDate & toDate
      alert(`Filter applied from ${this.fromDate} to ${this.toDate}`);
    },
  },
};
</script>
