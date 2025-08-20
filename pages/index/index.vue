<template>
	<view class="box" hover-class="box-hover" hover-stay-time="40">
		<view class="inner" hover-class="inner-hover" hover-stop-propagation>内部元素</view>
	</view>
	
	<view>----</view>
	
	<scroll-view scroll-y class="scroll-view">
		<view>子元素</view>
		<view>子元素</view>
		<view>子元素</view>
		<view>子元素</view>
		<view>子元素</view>
		<view>子元素</view>
		<view>子元素</view>
		<view>子元素</view>
		<view>子元素</view>
		<view>子元素</view>
		<view>子元素</view>
		<view>子元素</view>
		<view>子元素</view>
	</scroll-view>
</template>

<script setup>
</script>

<style>
	.box {
		width: 200px;
		height: 200px;
		background: #ccc;
	}
	.box-hover {
		background: orange;
		width: 300px;
	}
	.inner {
		width: 100px;
		height: 100px;
		background: red;
	}
	.inner-hover {
		background: greenyellow;
	}
	.scroll-view {
		width: 80%;
		height: 220px;
		border:1px solid red;
	}
</style>
