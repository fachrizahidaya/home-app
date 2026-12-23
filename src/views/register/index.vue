<template>
  <main class="page">
    <section class="card">
      <aside class="hero">
        <span class="logo" aria-hidden="true">*</span>
        <div class="hero-copy">
          <p>You can easily</p>
          <h2>Connect your personal hub for clarity and productivity</h2>
        </div>
      </aside>
      <div class="form-panel">
        <span class="logo logo-purple">*</span>
        <h1>Create an account</h1>
        <p class="subtitle">
          Create your tasks, notes, and projects anytime, anywhere - and keep everything
          flowing in one place.
        </p>
        <form @submit.prevent="handleRegister">
          <div class="field">
            <label for="full-name">Name</label>
            <input type="text" id="full-name" v-model="form.name" />
            <p v-if="submitted && !form.name.trim()" class="password-warning">
              Name must be filled
            </p>
          </div>
          <div class="field">
            <label for="email">Email</label>
            <input
              type="email"
              id="email"
              placeholder="yourmail@provider.com"
              v-model="form.email"
            />

            <p v-if="authStore.state.error" class="password-warning">
              {{ authStore.state.error }}
            </p>
          </div>

          <div class="field">
            <label for="password">Password</label>
            <div class="password-field">
              <input
                :type="showPassword ? 'text' : 'password'"
                id="password"
                v-model="form.password"
              />
              <button
                type="button"
                aria-label="Show password"
                @click="showPassword = !showPassword"
              >
                {{ showPassword ? "Hide" : "Show" }}
              </button>
            </div>

            <p v-if="form.password && !isPasswordValid" class="password-warning">
              Password must be at least 8 characters
            </p>
          </div>

          <div class="field">
            <label for="password-confirmation">Confirm Password</label>
            <div class="password-field">
              <input
                :type="showConfirmPassword ? 'text' : 'password'"
                id="password-confirmation"
                v-model="form.password_confirmation"
              />
              <button
                type="button"
                aria-label="Show password confirmation"
                @click="showConfirmPassword = !showConfirmPassword"
              >
                {{ showConfirmPassword ? "Hide" : "Show" }}
              </button>
            </div>

            <p v-if="isPasswordFilled && !isPasswordMatch" class="password-warning">
              Password do not match
            </p>
          </div>

          <button class="submit" type="submit" :disabled="!canSubmit">Sign Up</button>
        </form>
        <div class="divider"><span>or</span></div>
        <p class="switch">
          Already have an account? <router-link to="/login">Log In </router-link>
        </p>
      </div>
    </section>
  </main>
</template>

<script setup>
import { reactive, computed, ref } from "vue";
import { useRouter } from "vue-router";
import { useAuthStore } from "@/stores/auth";
import "@/style/register.css";

const router = useRouter();
const authStore = useAuthStore();
const showPassword = ref(false);
const showConfirmPassword = ref(false);
const submitted = ref(false);

let errorTimeout = null;

const form = reactive({
  name: "",
  email: "",
  password: "",
  password_confirmation: "",
});

const isPasswordMatch = computed(() => {
  return (
    form.password &&
    form.password_confirmation &&
    form.password === form.password_confirmation
  );
});

const isPasswordFilled = computed(() => {
  return form.password && form.password_confirmation;
});

const isEmailValid = computed(() => {
  return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(form.email.trim());
});

const isPasswordValid = computed(() => {
  return form.password.length >= 8;
});

const canSubmit = computed(() => {
  return (
    form.name.trim() &&
    isEmailValid.value &&
    isPasswordValid.value &&
    isPasswordMatch.value &&
    !authStore.state.loading
  );
});

const handleRegister = async () => {
  submitted.value = true;
  if (
    !form.name.trim() ||
    !form.email.trim() ||
    !form.password ||
    !form.password_confirmation
  ) {
    return;
  }

  authStore.clearError();

  if (!isPasswordMatch.value) {
    authStore.state.error = "Passwords do not match";
    return;
  }

  if (errorTimeout) clearTimeout(errorTimeout);

  const result = await authStore.register(form);

  if (result.requiresVerification || result.success) {
    localStorage.setItem("otp_expired_at", String(Date.now() + 90 * 1000));

    router.push({
      path: "/verify-otp",
      query: { email_token: result.emailToken },
    });
  }

  errorTimeout = setTimeout(() => {
    authStore.clearError();
  }, 3000);
};
</script>
