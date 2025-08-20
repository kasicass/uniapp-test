<template>
	<view>
		<swiper
			indicator-dots
			indicator-color="rgba(255,255,255,0.3)"
			indicator-active-color="red"
			circular
			autoplay
			interval="2000">
			<swiper-item>11111</swiper-item>
			<swiper-item>22222</swiper-item>
			<swiper-item>33333</swiper-item>
			<swiper-item>44444</swiper-item>
		</swiper>
	</view>
</template>

<script setup>
</script>

<style lang="scss">
	swiper {
		width: 50Vw;
		height: 200px;
		border: 1px solid green;
		
		swiper-item {
			width: 100%;
			height: 100%;
			background: pink;
		}
		
		swiper-item:nth-child(2n) {
			background: orange;
		}
	}
</style>
