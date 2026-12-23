<template>
  <div class="otp-container">
    <div class="otp-card">
      <div class="otp-header">
        <h1>Verify Email</h1>
        <p class="tagline">Enter the 6-digit code sent to your email</p>
      </div>

      <form @submit.prevent.stop="handleVerify" class="otp-form">
        <div v-if="authStore.state.error" class="error-message">
          {{ authStore.state.error }}
        </div>

        <div v-else-if="authStore.state.successMessage" class="success-message">
          {{ authStore.state.successMessage }}
        </div>

        <div class="otp-boxes">
          <input
            class="otp-box"
            type="text"
            v-for="(_, index) in digits"
            :key="index"
            :ref="(el) => (boxRefs[index] = el)"
            inputmode="numeric"
            maxlength="1"
            :value="digits[index]"
            @input="onInput(index, $event)"
            @keydown="onKeyDown(index, $event)"
            @paste="onPaste"
          />
        </div>

        <button
          class="submit"
          type="submit"
          :disabled="otpValue.length < 6 || verifyLoading"
        >
          {{ verifyLoading ? "Submitting" : "Submit" }}
        </button>
        <button
          class="resend"
          type="button"
          :disabled="remainingTime > 0 || resendLoading"
          @click="handleResend"
        >
          <span v-if="remainingTime > 0"> Resend in {{ formatTime() }} </span>
          <span v-else> Resend OTP </span>
        </button>
      </form>
    </div>
  </div>
</template>

<script setup>
import { reactive, ref, onMounted, onUnmounted, computed } from "vue";
import { useRoute, useRouter } from "vue-router";
import { useAuthStore } from "@/stores/auth";
import "@/style/verify-otp.css";

const route = useRoute();
const router = useRouter();
const authStore = useAuthStore();

const COUNTDOWN_DURATION = 90;
let messageTimeout = null;
let errorTimeout = null;
const verifyLoading = ref(false);
const resendLoading = ref(false);

const form = reactive({
  emailToken: route.query.email_token || "",
  otp: "",
});

const digits = ref(["", "", "", "", "", ""]);
const boxRefs = ref([]);

const otpValue = computed(() => digits.value.join(""));

const focusBox = (index) => {
  boxRefs.value[index]?.focus();
};

const onInput = (index, event) => {
  const digit = event?.target?.value?.replace(/\D/g, "").slice(-1);
  digits.value[index] = digit;
  event.target.value = digit;
  form.otp = otpValue.value;
  if (digit && index < 5) {
    focusBox(index + 1);
  }
};

const onKeyDown = (index, event) => {
  if (event.key === "Backspace" && !digits.value[index] && index > 0) {
    focusBox(index - 1);
  }
};

const onPaste = (event) => {
  event.preventDefault();
  const pasted = event?.clipboardData?.getData("text").replace();

  pasted?.split("").forEach((digit, index) => {
    digits.value[index] = digit;
  });

  form.otp = otpValue.value;
  focusBox(Math.min(pasted?.length, 5));
};

const remainingTime = ref(0);
let timer = null;

const startCountdown = (seconds) => {
  remainingTime.value = seconds;

  localStorage.setItem("otp_expired_at", Date.now() + seconds * 1000);

  if (timer) clearInterval(timer);

  timer = setInterval(() => {
    if (remainingTime.value > 0) {
      remainingTime.value--;
    } else {
      clearInterval(timer);
    }
  }, 1000);
};

const restoreCountdown = () => {
  const expiredAt = localStorage.getItem("otp_expired_at");

  if (expiredAt) {
    const diff = Math.floor((expiredAt - Date.now()) / 1000);
    if (diff > 0) {
      startCountdown(diff);
    }
  } else {
    startCountdown(COUNTDOWN_DURATION);
  }
};

onMounted(() => {
  restoreCountdown();
});

onUnmounted(() => {
  if (timer) clearInterval(timer);
});

const formatTime = () => {
  const minutes = Math.floor(remainingTime.value / 60);
  const seconds = remainingTime.value % 60;
  return `${minutes}:${seconds.toString().padStart(2, "0")}`;
};

const handleVerify = async () => {
  authStore.clearError();
  authStore.clearSuccess();

  if (errorTimeout) clearTimeout(errorTimeout);

  verifyLoading.value = true;

  try {
    const result = await authStore.verifyOtp({
      email_token: form.emailToken,
      otp: form.otp,
    });

    if (result.success) {
      router.push({
        path: "/login",
        query: {
          verified: "true",
        },
      });
    } else {
      errorTimeout = setTimeout(() => {
        authStore.clearError();
      }, 3000);
    }
  } finally {
    verifyLoading.value = false;
  }
};

const handleResend = async () => {
  authStore.clearError();
  authStore.clearSuccess();

  if (messageTimeout) clearTimeout(messageTimeout);

  resendLoading.value = true;

  try {
    const result = await authStore.resendOtp(form.emailToken);

    if (result.success) {
      startCountdown(COUNTDOWN_DURATION);

      messageTimeout = setTimeout(() => {
        authStore.clearSuccess();
      }, 3000);
    }
  } finally {
    resendLoading.value = false;
  }
};
</script>
