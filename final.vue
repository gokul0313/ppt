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
      <v-toolbar-title>User Management</v-toolbar-title>
    </v-app-bar>

    <v-main>
      <v-container>
        <!-- Filters -->
        <v-card class="pa-4 mb-6">
          <v-card-title>
            Filter Users
            <v-spacer />
            <v-select
              v-model="filter"
              :items="['All', 'Active', 'Inactive', 'Reject', 'InProgress']"
              label="Status"
              outlined
              dense
              style="max-width: 200px"
            />
            <v-btn color="primary" class="ml-2" @click="applyFilter"
              >Apply</v-btn
            >
          </v-card-title>
        </v-card>

        <!-- User Table -->
        <v-data-table
          :headers="headers"
          :items="filteredUsers"
          class="elevation-1"
        >
          <template v-slot:item.actions="{ item }">
            <v-btn small color="info" @click="viewUser(item)">Info</v-btn>
            <v-btn small color="green" @click="updateStatus(item, 'Active')"
              >Active</v-btn
            >
            <v-btn small color="orange" @click="updateStatus(item, 'Inactive')"
              >Inactive</v-btn
            >
            <v-btn small color="red" @click="updateStatus(item, 'Reject')"
              >Reject</v-btn
            >
            <v-btn small color="blue" @click="updateStatus(item, 'InProgress')"
              >InProgress</v-btn
            >
          </template>
        </v-data-table>
      </v-container>
    </v-main>

    <!-- User Info Dialog -->
    <v-dialog v-model="infoDialog" max-width="500">
      <v-card>
        <v-card-title>User Information</v-card-title>
        <v-card-text>
          <div><strong>Name:</strong> {{ selectedUser?.name }}</div>
          <div><strong>Email:</strong> {{ selectedUser?.email }}</div>
          <div><strong>Mobile:</strong> {{ selectedUser?.mobile }}</div>
          <div><strong>Status:</strong> {{ selectedUser?.status }}</div>
          <hr />
          <div><strong>Father:</strong> {{ selectedUser?.fatherName }}</div>
          <div><strong>Mother:</strong> {{ selectedUser?.motherName }}</div>
          <div><strong>Address:</strong> {{ selectedUser?.address }}</div>
          <div><strong>Income:</strong> {{ selectedUser?.incomeRange }}</div>
          <hr />
          <div><strong>Bank:</strong> {{ selectedUser?.bankName }}</div>
          <div><strong>Branch:</strong> {{ selectedUser?.branch }}</div>
          <div><strong>Account:</strong> {{ selectedUser?.accountNumber }}</div>
          <div><strong>IFSC:</strong> {{ selectedUser?.ifsc }}</div>
        </v-card-text>
        <v-card-actions>
          <v-spacer />
          <v-btn text @click="infoDialog = false">Close</v-btn>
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
  name: "UserManagement",
  data() {
    return {
      drawer: false,
      filter: "All",
      headers: [
        { text: "Name", value: "name" },
        { text: "Email", value: "email" },
        { text: "Mobile", value: "mobile" },
        { text: "Status", value: "status" },
        { text: "Actions", value: "actions", sortable: false },
      ],
      users: [
        {
          name: "John Doe",
          email: "john@test.com",
          mobile: "9876543210",
          status: "Active",
          fatherName: "Mr. Doe",
          motherName: "Mrs. Doe",
          address: "Chennai, TN",
          incomeRange: "5-10 Lakh",
          bankName: "Mock Bank Ltd",
          branch: "Chennai",
          accountNumber: "****1234",
          ifsc: "MOCK0001",
        },
        {
          name: "Jane Smith",
          email: "jane@test.com",
          mobile: "9876540000",
          status: "InProgress",
          fatherName: "Mr. Smith",
          motherName: "Mrs. Smith",
          address: "Bangalore, KA",
          incomeRange: "1-5 Lakh",
          bankName: "Demo Bank",
          branch: "Bangalore",
          accountNumber: "****5678",
          ifsc: "DEMO0002",
        },
      ],
      infoDialog: false,
      selectedUser: null,
      snackbar: false,
      snackbarMessage: "",
      snackbarColor: "red",
    };
  },
  computed: {
    filteredUsers() {
      if (this.filter === "All") return this.users;
      return this.users.filter((u) => u.status === this.filter);
    },
  },
  methods: {
    applyFilter() {
      // Just triggers computed property
      this.showSuccess(`Filter applied: ${this.filter}`);
    },
    viewUser(user) {
      this.selectedUser = user;
      this.infoDialog = true;
    },
    updateStatus(user, status) {
      user.status = status;
      this.showSuccess(`User ${user.name} set to ${status}`);
    },
    showSuccess(msg) {
      this.snackbarMessage = msg;
      this.snackbarColor = "green";
      this.snackbar = true;
    },
  },
};
</script>
