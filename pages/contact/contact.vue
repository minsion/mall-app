<template>
	<view class="container">
		<view class="list-cell b-b">
			<text class="cell-tit">
				Have a question about it? Our Customer Service Team is here to help with expert support and quick solutions. Reach out by phone, email; we’ll make sure you’re back on the water in no time.
			</text>
		</view>
		<view class="list-cell b-b">
			<text class="cell-tit">
				Phone:  512-662-1526
				Email：wvwaveteam@gmail.com
				Hours of Operation
				Monday – Friday: 9:00 AM – 5:00 PM CST
				We’re closed on weekends and major U.S. holidays.
			</text>
		</view>
		<view class="list-cell b-b">
			<text class="cell-tit">
				Special Holiday Hours
				We’re extending our hours during the holiday season to better serve you:
				Friday, November 28 – 7:00 AM to 7:00 PM
				Saturday, November 29 – 7:00 AM to 7:00 PM
				Sunday, November 30 – 7:00 AM to 7:00 PM
				Monday, December 1 – 7:00 AM to 7:00 PM
				Tuesday, December 2 – 7:00 AM to 7:00 PM
			</text>
		</view>
		<view class="list-cell b-b">
			<text class="cell-tit">
				Social media:
				https://www.tiktok.com/@wvwave
				https://youtube.com/@wvwave-life
			</text>
		</view>
		<view class="list-cell b-b">
			<text class="cell-tit">
				Company info:
				Links:
			</text>
		</view>
	</view>
</template>

<script>
	import {  
	    mapMutations  
	} from 'vuex';
	export default {
		data() {
			return {
				
			};
		}
	}
</script>

<style lang='scss'>
	page{
		background: $page-color-base;
	}
	.list-cell{
		display:flex;
		align-items:baseline;
		padding: 20upx $page-row-spacing;
		line-height:60upx;
		position:relative;
		background: #fff;
		justify-content: center;
		&.cell-hover{
			background:#fafafa;
		}
		&.b-b:after{
			left: 30upx;
		}
		&.m-t{
			margin-top: 16upx; 
		}
		.cell-tit{
			flex: 1;
			font-size: $font-base + 2upx;
			color: $font-color-dark;
			margin-right:10upx;
		}
		.cell-tip{
			font-size: $font-base;
			color: $font-color-light;
		}
	}
</style>
