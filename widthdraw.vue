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
      <v-toolbar-title>Fund Management</v-toolbar-title>
    </v-app-bar>

    <v-main>
      <v-container>
        <!-- Bank Details -->
        <v-card class="pa-4 mb-6">
          <v-card-title>Bank Details</v-card-title>
          <v-card-text>
            <div><strong>Bank:</strong> {{ bank.bankName }}</div>
            <div><strong>Branch:</strong> {{ bank.branch }}</div>
            <div><strong>Account:</strong> {{ bank.accountNumber }}</div>
            <div><strong>IFSC:</strong> {{ bank.ifsc }}</div>
          </v-card-text>
        </v-card>

        <!-- Withdraw Section -->
        <v-card class="pa-4 mb-6">
          <v-card-title>Withdraw Amount (Max: 2000)</v-card-title>
          <v-card-text>
            <v-text-field
              v-model="withdrawAmount"
              label="Enter Withdraw Amount"
              type="number"
              outlined
              dense
            />
          </v-card-text>
          <v-card-actions>
            <v-btn color="error" @click="confirmWithdraw">Withdraw</v-btn>
          </v-card-actions>
        </v-card>

        <!-- Add Fund Section -->
        <v-card class="pa-4">
          <v-card-title>Add Fund (Max: 5000)</v-card-title>
          <v-card-text>
            <v-text-field
              v-model="addAmount"
              label="Enter Add Fund Amount"
              type="number"
              outlined
              dense
            />
          </v-card-text>
          <v-card-actions>
            <v-btn color="success" @click="confirmAdd">Add Fund</v-btn>
          </v-card-actions>
        </v-card>
      </v-container>
    </v-main>

    <!-- Withdraw Confirmation Dialog -->
    <v-dialog v-model="withdrawDialog" max-width="400">
      <v-card>
        <v-card-title>Confirm Withdraw</v-card-title>
        <v-card-text>
          Your withdraw amount is {{ withdrawAmount }}.<br />
          Do you want to proceed?
        </v-card-text>
        <v-card-actions>
          <v-spacer />
          <v-btn text @click="withdrawDialog = false">Cancel</v-btn>
          <v-btn color="error" @click="doWithdraw">Confirm</v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>

    <!-- Add Fund Confirmation Dialog -->
    <v-dialog v-model="addDialog" max-width="400">
      <v-card>
        <v-card-title>Confirm Add Fund</v-card-title>
        <v-card-text>
          You are adding {{ addAmount }} to your account.<br />
          Do you want to proceed?
        </v-card-text>
        <v-card-actions>
          <v-spacer />
          <v-btn text @click="addDialog = false">Cancel</v-btn>
          <v-btn color="success" @click="doAddFund">Confirm</v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>

    <!-- Snackbar -->
    <v-snackbar v-model="snackbar" :color="snackbarColor" timeout="3000">
      {{ snackbarMessage }}
    </v-snackbar>
  </v-app>
</template>

<script>
export default {
  name: "Fund",
  data() {
    return {
      drawer: false,
      withdrawAmount: null,
      addAmount: null,
      withdrawDialog: false,
      addDialog: false,
      snackbar: false,
      snackbarMessage: "",
      snackbarColor: "red",
      bank: {
        bankName: "Mock Bank Ltd.",
        branch: "Chennai Main Branch",
        accountNumber: "****1234",
        ifsc: "MOCK0001",
      },
    };
  },
  methods: {
    confirmWithdraw() {
      if (!this.withdrawAmount || this.withdrawAmount > 2000) {
        this.showError("Withdraw amount must be ≤ 2000");
        return;
      }
      this.withdrawDialog = true;
    },
    confirmAdd() {
      if (!this.addAmount || this.addAmount > 5000) {
        this.showError("Add Fund amount must be ≤ 5000");
        return;
      }
      this.addDialog = true;
    },
    doWithdraw() {
      this.withdrawDialog = false;
      this.showSuccess(`Withdrawn ₹${this.withdrawAmount} successfully`);
      this.withdrawAmount = null;
    },
    doAddFund() {
      this.addDialog = false;
      this.showSuccess(`Added ₹${this.addAmount} successfully`);
      this.addAmount = null;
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
