<script setup>
defineProps({ courseId: { type: String, default: '' } });
import NailCourseCampaign from './NailCourseCampaign.vue';
import NailCourseProgram from './NailCourseProgram.vue';
import ManicureCourseProgram from './ManicureCourseProgram.vue';
import NailCoursePrices from './NailCoursePrices.vue';
import ManicureCoursePrices from './ManicureCoursePrices.vue';
</script>
<template>
<article class="payment-information-page nail-course">
<header class="course-heading"><p class="eyebrow">ACADEMIA DA MANICURE</p><h1>Valores e formas de pagamento</h1><p v-if="courseId==='manicure-pedicure'">Curso de Manicure e Pedicure Profissionalizante: confira os brindes da campanha e valide seu voucher de R$ 100 ao final desta página.</p><p v-else>Confira a campanha de brindes, a programação das turmas, as condições de pagamento e valide seu voucher de R$ 100 ao final desta página.</p></header>
<NailCourseCampaign :course-id="courseId"/>
<ManicureCourseProgram v-if="courseId==='manicure-pedicure'"/><NailCourseProgram v-else :show-groups="false"/>
<ManicureCoursePrices v-if="courseId==='manicure-pedicure'"/><NailCoursePrices v-else :course-id="courseId"/>
</article>
</template>
