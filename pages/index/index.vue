<template>
	<scroll-view scroll-x class="scroll-view">
		<view class="box">子元素</view>
		<view class="box">子元素</view>
		<view class="box">子元素</view>
		<view class="box">子元素</view>
		<view class="box">子元素</view>
		<view class="box">子元素</view>
		<view class="box">子元素</view>
		<view class="box">子元素</view>
		<view class="box">子元素</view>
		<view class="box">子元素</view>
		<view class="box">子元素</view>
		<view class="box">子元素</view>
		<view class="box">子元素</view>
		<view class="box">子元素</view>
		<view class="box">子元素</view>
		<view class="box">子元素</view>
		<view class="box">子元素</view>
		<view class="box">子元素</view>
		<view class="box">子元素</view>
		<view class="box">子元素</view>
	</scroll-view>
</template>

<script setup>
</script>

<style lang="scss">
	.scroll-view {
		width: 80%;
		height: 220px;
		border:1px solid red;
		white-space: nowrap;
		
		.box {
			width: 100px;
			height: 100px;
			background: green;
			display: inline-block;
			margin: 5px;
		}
	}
</style>
