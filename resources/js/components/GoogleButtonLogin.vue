<script setup>
import PrimaryButtonWhite from '@/Components/PrimaryButtonWhite.vue';
import GoogleLogo from '@/Components/GoogleLogo.vue';

const googleLogin = () => {
    window.location.href = '/google-auth/redirect';
};
</script>

<template>
    <PrimaryButtonWhite class="w-full justify-center" @click="googleLogin">
        <GoogleLogo class="w-[14px]" />
        <span class="px-2"> Inicia sesión con Google </span>
    </PrimaryButtonWhite>
</template>
