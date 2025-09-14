<template>
  <v-app>
    <!-- Drawer -->
    <v-navigation-drawer app v-model="drawer" clipped>
      <v-list dense>
        <v-list-item link @click="$router.push('/dashboard')">
          <v-list-item-title>Dashboard</v-list-item-title>
        </v-list-item>
        <v-list-item link @click="$router.push('/fund')">
          <v-list-item-title>Add/Withdraw Fund</v-list-item-title>
        </v-list-item>
        <v-list-item link @click="$router.push('/trading')">
          <v-list-item-title>Trading</v-list-item-title>
        </v-list-item>
        <v-list-item link @click="$router.push('/billing')">
          <v-list-item-title>Billing</v-list-item-title>
        </v-list-item>
      </v-list>
    </v-navigation-drawer>

    <v-app-bar app clipped-left color="primary" dark>
      <v-app-bar-nav-icon @click="drawer = !drawer" />
      <v-toolbar-title>Billing</v-toolbar-title>
    </v-app-bar>

    <v-main>
      <v-container>
        <!-- Filters -->
        <v-card class="pa-4 mb-6">
          <v-card-title>
            Transaction Filters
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
            <v-btn color="primary" class="ml-2" @click="filterTransactions"
              >Filter</v-btn
            >
          </v-card-title>
        </v-card>

        <!-- Tabs -->
        <v-tabs v-model="tab">
          <v-tab>Trade Transactions</v-tab>
          <v-tab>Account Transactions</v-tab>
        </v-tabs>

        <v-tabs-items v-model="tab">
          <!-- Trade Transactions -->
          <v-tab-item>
            <v-card flat>
              <v-card-title>
                Trade Transactions
                <v-spacer />
                <v-btn color="primary" @click="downloadCSV('trade')"
                  >Download CSV</v-btn
                >
              </v-card-title>
              <v-data-table
                :headers="headers"
                :items="tradeTransactions"
                class="elevation-1"
              />
            </v-card>
          </v-tab-item>

          <!-- Account Transactions -->
          <v-tab-item>
            <v-card flat>
              <v-card-title>
                Account Transactions
                <v-spacer />
                <v-btn color="primary" @click="downloadCSV('account')"
                  >Download CSV</v-btn
                >
              </v-card-title>
              <v-data-table
                :headers="headers"
                :items="accountTransactions"
                class="elevation-1"
              />
            </v-card>
          </v-tab-item>
        </v-tabs-items>
      </v-container>
    </v-main>

    <!-- Snackbar -->
    <v-snackbar v-model="snackbar" :color="snackbarColor" timeout="3000">
      {{ snackbarMessage }}
    </v-snackbar>
  </v-app>
</template>

<script>
export default {
  name: "Billing",
  data() {
    return {
      drawer: false,
      tab: 0,
      fromDate: null,
      toDate: null,
      fromMenu: false,
      toMenu: false,
      headers: [
        { text: "Date", value: "date" },
        { text: "Type", value: "type" },
        { text: "Amount", value: "amount" },
      ],
      allTradeTransactions: [
        { date: "2025-09-01", type: "BUY", amount: 1000 },
        { date: "2025-09-05", type: "SELL", amount: 500 },
        { date: "2025-09-10", type: "BUY", amount: 2000 },
      ],
      allAccountTransactions: [
        { date: "2025-09-02", type: "Withdraw", amount: 1500 },
        { date: "2025-09-06", type: "Add Fund", amount: 2500 },
      ],
      tradeTransactions: [],
      accountTransactions: [],
      snackbar: false,
      snackbarMessage: "",
      snackbarColor: "red",
    };
  },
  mounted() {
    this.tradeTransactions = this.allTradeTransactions;
    this.accountTransactions = this.allAccountTransactions;
  },
  methods: {
    filterTransactions() {
      if (this.fromDate && this.toDate) {
        this.tradeTransactions = this.allTradeTransactions.filter((t) => {
          return t.date >= this.fromDate && t.date <= this.toDate;
        });
        this.accountTransactions = this.allAccountTransactions.filter((t) => {
          return t.date >= this.fromDate && t.date <= this.toDate;
        });
      } else {
        this.tradeTransactions = this.allTradeTransactions;
        this.accountTransactions = this.allAccountTransactions;
      }
    },
    downloadCSV(type) {
      let items =
        type === "trade" ? this.tradeTransactions : this.accountTransactions;
      if (!items.length) {
        this.showError("No data available to download");
        return;
      }
      let csvContent =
        "data:text/csv;charset=utf-8," +
        ["Date,Type,Amount"]
          .concat(items.map((i) => `${i.date},${i.type},${i.amount}`))
          .join("\n");

      let link = document.createElement("a");
      link.setAttribute("href", encodeURI(csvContent));
      link.setAttribute(
        "download",
        `${type}-transactions-${new Date().toISOString().slice(0, 10)}.csv`
      );
      document.body.appendChild(link);
      link.click();
      document.body.removeChild(link);

      this.showSuccess("CSV downloaded successfully");
    },
    showError(msg) {
      this.snackbarMessage = msg;
      this.snackbarColor = "red";
      this.snackbar = true;
    },
    showSuccess(msg) {
      this.snackbarMessage = msg;
      this.snackbarColor = "green";
      this.snackbar = true;
    },
  },
};
</script>
