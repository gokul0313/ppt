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
      <v-toolbar-title>Trading</v-toolbar-title>
    </v-app-bar>

    <v-main>
      <v-container>
        <!-- Tabs -->
        <v-tabs v-model="tab">
          <v-tab>All Shares</v-tab>
          <v-tab>My Cart</v-tab>
        </v-tabs>

        <v-tabs-items v-model="tab">
          <!-- All Shares -->
          <v-tab-item>
            <v-card flat>
              <v-card-title>
                All Shares
                <v-spacer />
                <v-select
                  v-model="filter"
                  :items="['All', 'NSC', 'BSC', 'MCX']"
                  label="Filter"
                  outlined
                  dense
                  style="max-width: 150px"
                />
              </v-card-title>

              <v-data-table
                :headers="headers"
                :items="filteredShares"
                item-key="name"
                class="elevation-1"
              >
                <template v-slot:item.actions="{ item }">
                  <v-btn small color="success" @click="openBuyDialog(item)"
                    >Buy</v-btn
                  >
                  <v-btn small color="error" @click="openSellDialog(item)"
                    >Sell</v-btn
                  >
                </template>
              </v-data-table>
            </v-card>
          </v-tab-item>

          <!-- My Cart -->
          <v-tab-item>
            <v-card flat>
              <v-card-title>My Cart</v-card-title>
              <v-data-table
                :headers="headers"
                :items="cart"
                item-key="name"
                class="elevation-1"
              >
                <template v-slot:item.actions="{ item }">
                  <v-btn small color="error" @click="openSellDialog(item)"
                    >Sell</v-btn
                  >
                </template>
              </v-data-table>
            </v-card>
          </v-tab-item>
        </v-tabs-items>
      </v-container>
    </v-main>

    <!-- Buy Dialog -->
    <v-dialog v-model="buyDialog" max-width="400">
      <v-card>
        <v-card-title>Buy {{ selectedShare?.name }}</v-card-title>
        <v-card-text>
          <div>Price: ₹{{ selectedShare?.price }}</div>
          <v-text-field
            v-model="buyQuantity"
            label="Quantity"
            type="number"
            outlined
            dense
          />
        </v-card-text>
        <v-card-actions>
          <v-spacer />
          <v-btn text @click="buyDialog = false">Cancel</v-btn>
          <v-btn color="success" @click="doBuy">Confirm</v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>

    <!-- Sell Dialog -->
    <v-dialog v-model="sellDialog" max-width="400">
      <v-card>
        <v-card-title>Sell {{ selectedShare?.name }}</v-card-title>
        <v-card-text>
          <div>Price: ₹{{ selectedShare?.price }}</div>
          <v-text-field
            v-model="sellQuantity"
            label="Quantity"
            type="number"
            outlined
            dense
          />
        </v-card-text>
        <v-card-actions>
          <v-spacer />
          <v-btn text @click="sellDialog = false">Cancel</v-btn>
          <v-btn color="error" @click="doSell">Confirm</v-btn>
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
  name: "Trading",
  data() {
    return {
      drawer: false,
      tab: 0,
      filter: "All",
      headers: [
        { text: "Share Name", value: "name" },
        { text: "Segment", value: "segment" },
        { text: "Price", value: "price" },
        { text: "Quantity", value: "quantity" },
        { text: "Actions", value: "actions", sortable: false },
      ],
      shares: [
        { name: "ABC Ltd", segment: "NSC", price: 847, quantity: 0 },
        { name: "XYZ Corp", segment: "BSC", price: 542, quantity: 0 },
        { name: "LMN Traders", segment: "MCX", price: 1200, quantity: 0 },
        { name: "PQR Industries", segment: "NSC", price: 678, quantity: 0 },
      ],
      cart: [],
      buyDialog: false,
      sellDialog: false,
      selectedShare: null,
      buyQuantity: null,
      sellQuantity: null,
      snackbar: false,
      snackbarMessage: "",
      snackbarColor: "red",
    };
  },
  computed: {
    filteredShares() {
      if (this.filter === "All") return this.shares;
      return this.shares.filter((s) => s.segment === this.filter);
    },
  },
  methods: {
    openBuyDialog(item) {
      this.selectedShare = item;
      this.buyQuantity = null;
      this.buyDialog = true;
    },
    openSellDialog(item) {
      this.selectedShare = item;
      this.sellQuantity = null;
      this.sellDialog = true;
    },
    doBuy() {
      if (!this.buyQuantity || this.buyQuantity <= 0) {
        this.showError("Enter valid quantity");
        return;
      }
      this.selectedShare.quantity += parseInt(this.buyQuantity);
      if (!this.cart.find((c) => c.name === this.selectedShare.name)) {
        this.cart.push(this.selectedShare);
      }
      this.showSuccess(
        `Bought ${this.buyQuantity} of ${this.selectedShare.name}`
      );
      this.buyDialog = false;
    },
    doSell() {
      if (!this.sellQuantity || this.sellQuantity <= 0) {
        this.showError("Enter valid quantity");
        return;
      }
      if (this.selectedShare.quantity < this.sellQuantity) {
        this.showError("Not enough quantity to sell");
        return;
      }
      this.selectedShare.quantity -= parseInt(this.sellQuantity);
      if (this.selectedShare.quantity === 0) {
        this.cart = this.cart.filter((c) => c.name !== this.selectedShare.name);
      }
      this.showSuccess(
        `Sold ${this.sellQuantity} of ${this.selectedShare.name}`
      );
      this.sellDialog = false;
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
