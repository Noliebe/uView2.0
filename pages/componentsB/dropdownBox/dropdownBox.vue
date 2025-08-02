<template>
	<page-meta page-style="overflow-x: hidden;background-color:#ddd;min-height:100vh" />
	<view class="evalist">
		<l-navbar
			title="全部订单"
			:autoBack="true"
			bgColor="#fff"
			:placeholder="true"
		>
		</l-navbar>
		<view class="nz-my-order-header-wrap">
			<view class="time-bar px-30">
        
				<view class="flex j-sb flex-1 mb-20"  style="background-color: yellowgreen;">
					<view
						class="time-btn"
						style="justify-content: center"
						v-text="showFilterBeginTime"
					>
					</view>

					<view
						@tap="isShowFilterBox = !isShowFilterBox"
						class="nz-filter-show-btn"
						:class="{ 'filter-btn': isShowFilterBox }"
					>
						筛选
						<view class="u-icon-wrap">
							<u-icon
								name="arrow-down"
								color="#fff"
								size="12"
							></u-icon>
						</view>
					</view>
				</view>

				<view class="nz-filter-wrap">
					<view
						class="nz-filter"
						:class="{ collapse: isShowFilterBox }"
					>
						<view class="filter-select-wrap">
							<view class="filter-select-title"> 商品选择 </view>
							<view class="filter-select-options-list">
								<view class="filter-select-options selected"
									>悦曼国际会员免单节</view
								>
							</view>
						</view>
						<view class="filter-select-wrap">
							<view class="filter-select-title"> 门店选择 </view>
							<view class="filter-select-options-list">
								<view class="filter-select-options"
									>悦曼国际</view
								>
							</view>
						</view>

						<view class="filter-select-wrap">
							<view class="filter-select-title"> 门店选择 </view>
							<uni-datetime-picker
								v-model="filterBeginTime"
								type="daterange"
							>
							</uni-datetime-picker>
						</view>

						<view class="filter-btn">
							<view class="left-btn">重置</view>
							<view class="right-btn">确定</view>
						</view>
					</view>
				</view>
			</view>
		</view>
	</view>
</template>

<script>
// import { user_myContract } from "@/util/api/index.js";
const user_myContract = () =>
	Promise.resolve({
		data: [
			{
				name: "box",
				title: "aaaaaaa",
				subTitle: "12131231312321323",
				collapsed: false,
			},
		],
		page_no: 1,
		total: 1,
	});
export function zbTab() {
	let _lists = [];
	_lists.push({
		name: "我的订单",
		index: 0,
		value: 2,
	});
	_lists.push({
		name: "推广详情",
		index: 1,
		value: 3,
	});
	return _lists;
}
export default {
	data() {
		return {
			filterBeginTime: "",

			isShowFilterBox: false,

			nzTabbarName: "已核销",
			showList: false,
			isRefreshing: false,
			// tab
			currentIndex: 0,
			// tab 可选项
			tabLists: zbTab(),
			type: 2,
			hasMore: true,
			pageList: [],
			id: "",
			page_no: 1,
			list: [],
			// params1: {
			// 	page_no: 1,
			// 	page_size: 15,
			// },
			// 加载中
			isListLoading: false,
			// 没有更多
			isListNoMore: false,
			// 兼容用
			statusBarHeight: 0,

			user: {},
		};
	},
	onLoad(data) {
		this.id = data.id;
		// this.getPageList();
		this.statusBarHeight = getApp().globalData.statusBarHeight;
	},
	onShow() {
		this.resetPage();
	},
	computed: {
		showFilterBeginTime() {
			return this.filterBeginTime && this.filterBeginTime.length
				? this.filterBeginTime[0] + " 至 " + this.filterBeginTime[1]
				: "不限时间";
		},
	},
	methods: {
		handleView(item) {
			if (!item.file.length) {
				uni.showToast({
					title: "暂时没有合同信息",
					icon: "none",
				});
			} else {
				this.list = item.file.map((res) => ({
					name: res.name,
					url: res.url,
				}));
				this.showList = true;
			}
		},
		/** 切换 tab */
		handleChangeTab(e) {
			this.type = e.value;
			this.currentIndex = e.index;
			this.resetPage();
		},
		// 下拉刷新
		scrollup() {
			this.isRefreshing = true;
			this.resetPage();
		},
		/** 上拉加载时触发 */
		scrollLower() {
			if (!this.isListNoMore) {
				this.getPageList(this.page_no + 1);
			}
		},
		resetPage() {
			this.pageList = [];
			this.page_no = 1;
			this.isListNoMore = false;
			this.getPageList();
		},
		getPageList(page_no) {
			if (!this.isListLoading) {
				this.isListLoading = true;
				const qD = {
					page: this.page_no,
					id: this.id,
					// type 2出租 3出售
					type: this.type,
				};
				if (page_no) {
					qD.page_no = page_no;
				}

				user_myContract(qD)
					.then((res) => {
						this.page_no = page_no;
						const nV = res.data || [];
						if (this.page_no === 1) {
							this.pageList = nV;
						} else {
							this.pageList = [...this.pageList, ...nV];
						}
						if (this.pageList.length === res.total) {
							this.isListNoMore = true;
						}
					})
					.finally(() => {
						this.isListLoading = false;
						this.isRefreshing = false;
					});
			}
		},
		handleChageItemCollapse(row) {
			console.log("a", row);
			row.collapsed = !row.collapsed;
		},
	},
};
</script>
<!-- <style>
page {
  background: #f5f7fa;
}
</style> -->
<style lang="scss">
.nz-my-order-header-wrap {
	position: relative;
}

.flex {
	display: flex;
}
.j-sb {
	justify-content: space-between;
}
.flex-1 {
	flex: 1 1 auto;
}
.mb-20 {
	margin-bottom: 20rpx;
}

.time-bar {
	.time-btn {
		width: 360rpx;
		height: 40rpx;
		padding: 4rpx 16rpx;
		background: rgba(255, 255, 255, 0.2);
		border-radius: 40rpx;
		display: flex;
		align-items: center;

		font-size: 24rpx;
		line-height: 40rpx;
		.time-btn-text {
			display: inline-block;
			min-width: 132rpx;
			text-wrap: nowrap;
		}
		.time-btn-img {
			display: block;
			margin-left: 16rpx;
			margin-top: -5rpx;
		}
	}

	.nz-filter-show-btn {
		font-size: 24rpx;
		.u-icon-wrap {
			display: inline-block;
			transition: transform 0.3s;
			margin-left: 4rpx;
		}
		&.filter-btn {
			.u-icon-wrap {
				transform: rotate(180deg);
			}
		}
	}

	.nz-filter-wrap {
		position: relative;
		.nz-filter {
			position: absolute;
			z-index: 5;
			left: -30rpx;
			top: 0;
			width: 750rpx;
			// height: 0;
			padding: 0 32rpx;
			background-color: #fff;
			max-height: 0rpx;
			// transform: scaleY(0);
			transition: all .3s linear;
			// transition: all .3s;
			// margin: 0 -32rpx;
			overflow-y: auto;
			&.collapse {
				max-height: 100vh;
				// transform: scaleY(1);
			}
			.filter-select-wrap {
				&:first-child {
					margin-top: 24rpx;
				}
				.filter-select-title {
					font-size: 28rpx;
					color: #000000;
					margin-bottom: 8rpx;
				}
				.filter-select-options-list {
					display: flex;
					flex-wrap: wrap;
					.filter-select-options {
						padding: 12rpx 16rpx;
						margin-bottom: 24rpx;
						background: #f2f2f2;
						border-radius: 8rpx;
						font-weight: 400;
						font-size: 24rpx;
						color: #000000;
						text-align: center;
						& + .filter-select-options {
							margin-left: 24rpx;
						}
						&.selected {
							background-color: #be99ff;
							color: #fff;
							position: relative;
						}
					}
				}
			}
			.datetime-select-btn {
				font-weight: 400;
				font-size: 28rpx;
				color: #000000;
				display: flex;
				align-items: center;
				.datetime-btn {
					width: 312rpx;
					height: 64rpx;
					background: #ffffff;
					border-radius: 8rpx;
					border: 1rpx solid #d9d9d9;
					padding: 10rpx 16rpx;
					display: flex;
					align-items: center;
					.datetime-btn-text {
						//   display: inline-block;
						//   min-width: 132rpx;
						//   text-wrap: nowrap;
						flex: 1;
					}
					.datetime-btn-img {
						display: block;
						margin-left: 16rpx;
						margin-top: -5rpx;
					}
				}
				.join-adorn {
					font-weight: 400;
					font-size: 28rpx;
					color: #000000;
					padding: 0 16rpx;
				}
			}
		}
		.filter-btn {
      color: #fff;
			display: flex;
			margin: 24rpx -31rpx 0;
			.right-btn,
			.left-btn {
				text-align: center;
				line-height: 80rpx;
				flex: 1;
				height: 80rpx;
			}
			.left-btn {
				background: #b29cfa;
			}
			.right-btn {
				background: #5555e1;
			}
		}
	}
}

</style>
