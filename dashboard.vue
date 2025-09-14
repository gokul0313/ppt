<template>
  <v-app>
    <!-- Navigation Drawer -->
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
        <v-list-item link>
          <v-list-item-title>Profile</v-list-item-title>
        </v-list-item>
      </v-list>
    </v-navigation-drawer>

    <v-app-bar app clipped-left color="primary" dark>
      <v-app-bar-nav-icon @click="drawer = !drawer" />
      <v-toolbar-title>User Dashboard</v-toolbar-title>
    </v-app-bar>

    <v-main>
      <v-container>
        <!-- Balance & Invested Amount -->
        <v-row>
          <v-col cols="12" md="6">
            <v-card class="pa-4 text-center">
              <div class="text-h6">Current Balance</div>
              <div class="text-h5 font-weight-bold">{{ balance }}</div>
            </v-card>
          </v-col>
          <v-col cols="12" md="6">
            <v-card class="pa-4 text-center">
              <div class="text-h6">Invested Amount</div>
              <div class="text-h5 font-weight-bold">{{ invested }}</div>
            </v-card>
          </v-col>
        </v-row>

        <!-- Transaction History Filter -->
        <v-card class="mt-6">
          <v-card-title>
            Trade Transaction History
            <v-spacer />
            <v-menu
              ref="fromMenu"
              v-model="fromMenu"
              :close-on-content-click="false"
              transition="scale-transition"
              offset-y
            >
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

            <v-menu
              ref="toMenu"
              v-model="toMenu"
              :close-on-content-click="false"
              transition="scale-transition"
              offset-y
            >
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

          <v-data-table
            :headers="headers"
            :items="transactions"
            class="elevation-1"
          />
        </v-card>
      </v-container>
    </v-main>
  </v-app>
</template>

<script>
export default {
  name: "Dashboard",
  data() {
    return {
      drawer: false,
      balance: 2321,
      invested: 43455,
      fromDate: null,
      toDate: null,
      fromMenu: false,
      toMenu: false,
      headers: [
        { text: "Date", value: "date" },
        { text: "Type", value: "type" },
        { text: "Amount", value: "amount" },
      ],
      allTransactions: [
        { date: "2025-09-01", type: "BUY", amount: 1000 },
        { date: "2025-09-05", type: "SELL", amount: 500 },
        { date: "2025-09-10", type: "BUY", amount: 2000 },
      ],
      transactions: [],
    };
  },
  mounted() {
    // Default load all
    this.transactions = this.allTransactions;
  },
  methods: {
    filterTransactions() {
      if (this.fromDate && this.toDate) {
        this.transactions = this.allTransactions.filter((t) => {
          return t.date >= this.fromDate && t.date <= this.toDate;
        });
      } else {
        this.transactions = this.allTransactions;
      }
    },
  },
};
</script>
