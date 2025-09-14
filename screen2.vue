<template>
  <v-container>
    <v-card class="pa-6">
      <v-card-title class="text-h6">Personal & Bank Information</v-card-title>
      <v-card-text>
        <v-form ref="form" v-model="valid">
          <!-- Personal Details -->
          <v-row>
            <v-col cols="12" md="6">
              <v-text-field
                v-model="user.fatherName"
                label="Father Name"
                outlined
                dense
                :rules="[(v) => !!v || 'Father Name is required']"
              />
            </v-col>
            <v-col cols="12" md="6">
              <v-text-field
                v-model="user.motherName"
                label="Mother Name"
                outlined
                dense
                :rules="[(v) => !!v || 'Mother Name is required']"
              />
            </v-col>
          </v-row>

          <v-row>
            <v-col cols="12" md="6">
              <v-select
                v-model="user.incomeRange"
                :items="['<1 Lakh', '1-5 Lakh', '5-10 Lakh', '10+ Lakh']"
                label="Income Range"
                outlined
                dense
                :rules="[(v) => !!v || 'Income Range is required']"
              />
            </v-col>
            <v-col cols="12" md="6">
              <v-text-field
                v-model="user.address"
                label="Address"
                outlined
                dense
                :rules="[(v) => !!v || 'Address is required']"
              />
            </v-col>
          </v-row>

          <!-- Bank Details -->
          <v-row>
            <v-col cols="12" md="4">
              <v-text-field
                v-model="bank.ifsc"
                label="IFSC Code"
                outlined
                dense
                :rules="[(v) => !!v || 'IFSC Code is required']"
              />
            </v-col>
            <v-col cols="12" md="4">
              <v-text-field
                v-model="bank.accountNumber"
                label="Account Number"
                outlined
                dense
                :rules="[(v) => !!v || 'Account Number is required']"
              />
            </v-col>
            <v-col cols="12" md="4">
              <v-btn color="primary" @click="fetchBankDetails"
                >Get Bank Details</v-btn
              >
            </v-col>
          </v-row>

          <v-row>
            <v-col cols="12" md="6">
              <v-text-field
                v-model="bank.bankName"
                label="Bank Name"
                outlined
                dense
                readonly
              />
            </v-col>
            <v-col cols="12" md="6">
              <v-text-field
                v-model="bank.branch"
                label="Branch"
                outlined
                dense
                readonly
              />
            </v-col>
          </v-row>

          <!-- Segment Checkboxes -->
          <v-checkbox v-model="segments.NSC" label="NSC" />
          <v-checkbox v-model="segments.BSC" label="BSC" />
          <v-checkbox v-model="segments.MCX" label="MCX" />

          <!-- File Uploads -->
          <v-file-input
            v-model="bankProof"
            label="Upload Bank Proof (Required)"
            outlined
            dense
            :rules="[(v) => !!v || 'Bank Proof is required']"
          />
          <v-file-input
            v-model="statement"
            label="Upload 6 Months Bank Statement (Required)"
            outlined
            dense
            :rules="[(v) => !!v || 'Bank Statement is required']"
          />
        </v-form>
      </v-card-text>
      <v-card-actions>
        <v-btn color="primary" @click="handleSubmit">Submit</v-btn>
      </v-card-actions>
    </v-card>

    <!-- Snackbar for errors -->
    <v-snackbar v-model="snackbar" :color="snackbarColor" timeout="3000">
      {{ snackbarMessage }}
    </v-snackbar>
  </v-container>
</template>

<script>
export default {
  name: "PersonalBank",
  data() {
    return {
      valid: false,
      user: {
        fatherName: "",
        motherName: "",
        incomeRange: "",
        address: "",
      },
      bank: {
        ifsc: "",
        accountNumber: "",
        bankName: "",
        branch: "",
      },
      segments: {
        NSC: false,
        BSC: false,
        MCX: false,
      },
      bankProof: null,
      statement: null,
      snackbar: false,
      snackbarMessage: "",
      snackbarColor: "red",
    };
  },
  methods: {
    fetchBankDetails() {
      if (!this.bank.ifsc) {
        this.showError("Enter IFSC Code first");
        return;
      }
      // 👉 Mock API response
      this.bank.bankName = "Mock Bank Ltd.";
      this.bank.branch = "Chennai Main Branch";
      this.showSuccess("Bank details fetched");
    },
    handleSubmit() {
      if (!this.$refs.form.validate()) {
        this.showError("Please fill all required fields");
        return;
      }
      if (!this.bankProof || !this.statement) {
        this.showError("Bank Proof & Statement are required");
        return;
      }
      this.showSuccess("Register Successfully");
      this.$router.push("/dashboard");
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
