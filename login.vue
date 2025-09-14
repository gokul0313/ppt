<template>
  <v-container class="fill-height d-flex align-center justify-center">
    <v-card class="pa-6" width="400">
      <v-card-title class="text-h6">Login</v-card-title>
      <v-card-text>
        <v-form ref="loginForm" v-model="valid">
          <v-text-field
            v-model="form.name"
            label="Name"
            outlined
            dense
            :rules="[(v) => !!v || 'Name is required']"
          />
          <v-text-field
            v-model="form.mobile"
            label="Mobile Number"
            outlined
            dense
            :rules="[(v) => !!v || 'Mobile is required']"
          />
          <v-text-field
            v-model="form.email"
            label="Email"
            outlined
            dense
            :rules="[(v) => !!v || 'Email is required']"
          />
        </v-form>
      </v-card-text>
      <v-card-actions>
        <v-btn color="primary" @click="handleLogin">Login</v-btn>
      </v-card-actions>
    </v-card>

    <!-- Snackbar for errors -->
    <v-snackbar v-model="snackbar" color="red" timeout="3000">
      {{ errorMessage }}
    </v-snackbar>

    <!-- Dialog for status -->
    <v-dialog v-model="dialog" max-width="400">
      <v-card>
        <v-card-title>Status</v-card-title>
        <v-card-text>{{ dialogMessage }}</v-card-text>
        <v-card-actions>
          <v-btn color="primary" @click="closeDialog">OK</v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>
  </v-container>
</template>

<script>
export default {
  name: "Login",
  data() {
    return {
      valid: false,
      form: {
        name: "",
        mobile: "",
        email: "",
      },
      snackbar: false,
      errorMessage: "",
      dialog: false,
      dialogMessage: "",
    };
  },
  methods: {
    handleLogin() {
      if (!this.$refs.loginForm.validate()) {
        this.errorMessage = "Please fill all required fields";
        this.snackbar = true;
        return;
      }

      if (this.form.email === "blocked@test.com") {
        this.dialogMessage = "You are Blocked. Contact Admin.";
        this.dialog = true;
      } else if (this.form.email === "pending@test.com") {
        this.dialogMessage =
          "Verification ongoing. Please wait, your account will open within 24 hours.";
        this.dialog = true;
      } else {
        this.$router.push("/personal-bank");
      }
    },
    closeDialog() {
      this.dialog = false;
    },
  },
};
</script>
