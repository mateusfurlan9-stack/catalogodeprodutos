<script setup>
import {computed} from 'vue';
import {voucherMessage} from '../config/voucher';
import {siteConfig as c} from '../config/siteConfig';
const props=defineProps({ courseId: { type: String, default: '' } });
const voucherUrl=computed(()=>'https://wa.me/'+c.whatsapp.replace(/\D/g,'')+'?text='+encodeURIComponent(voucherMessage(props.courseId)));
</script>
<template><aside class="course-voucher"><p class="eyebrow">EXCLUSIVO PARA QUEM VEIO PELO SITE</p><h3>Garanta seu bônus de R$ 100 no valor do curso</h3><p>Valide seu voucher pelo WhatsApp com o nosso atendimento e garanta <strong>R$ 100 de desconto no curso</strong>, em qualquer uma das formas de pagamento.</p><a :href="voucherUrl" target="_blank" rel="noopener noreferrer" class="primary enrollment-button voucher-button"><i class="mdi mdi-whatsapp" aria-hidden="true"/><span>Clique aqui para validar seu voucher de R$ 100</span><i class="mdi mdi-arrow-top-right" aria-hidden="true"/></a></aside></template>
