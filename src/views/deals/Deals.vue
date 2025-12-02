<template>
  <div class="deals-page">
    <!-- 顶部搜索框 -->
    <div class="search-container">
      <van-search
        v-model="searchValue"
        placeholder="搜索特价商品"
        @search="onSearch"
      />
    </div>

    <!-- 天天低价商品框 -->
    <div class="daily-deals">
      <div class="daily-deals-header">
        <h2>天天低价</h2>
        <button class="view-all" @click="viewAllDeals">查看全部</button>
      </div>
      
      <div class="daily-deals-list">
        <van-swipe-cell v-for="product in dailyProducts" :key="product.id">
          <deal-product-card :product="product" @view-product="viewProduct"></deal-product-card>
        </van-swipe-cell>
      </div>
    </div>

    <!-- 分类表 -->
    <div class="category-tabs">
      <van-tabs v-model="activeCategory">
        <van-tab title="精选" :name="'selected'">
          <div class="category-products">
            <deal-product-card v-for="product in selectedProducts" :key="product.id" :product="product" @view-product="viewProduct"></deal-product-card>
          </div>
        </van-tab>

        <van-tab title="24h最热" :name="'hot24h'">
          <div class="category-products">
            <deal-product-card v-for="product in hot24hProducts" :key="product.id" :product="product" @view-product="viewProduct"></deal-product-card>
          </div>
        </van-tab>

        <van-tab title="3h最热" :name="'hot3h'">
          <div class="category-products">
            <deal-product-card v-for="product in hot3hProducts" :key="product.id" :product="product" @view-product="viewProduct"></deal-product-card>
          </div>
        </van-tab>

        <van-tab title="好价活动" :name="'promotions'">
          <div class="category-products">
            <deal-product-card v-for="product in promotionProducts" :key="product.id" :product="product" @view-product="viewProduct"></deal-product-card>
          </div>
        </van-tab>

        <van-tab title="食品" :name="'food'">
          <div class="category-products">
            <deal-product-card v-for="product in foodProducts" :key="product.id" :product="product" @view-product="viewProduct"></deal-product-card>
          </div>
        </van-tab>

        <van-tab title="居家" :name="'homeGoods'">
          <div class="category-products">
            <deal-product-card v-for="product in homeGoodsProducts" :key="product.id" :product="product" @view-product="viewProduct"></deal-product-card>
          </div>
        </van-tab>
      </van-tabs>
    </div>

    <!-- 我的爆料板块 -->
    <div class="my-deals">
      <div class="my-deals-header">
        <h2>我的爆料</h2>
        <button class="add-deal" @click="addDeal">+ 爆料低价商品</button>
      </div>
      
      <div class="my-deals-list" v-if="myDeals.length > 0">
        <div class="deal-item" v-for="deal in myDeals" :key="deal.id">
          <img :src="deal.image" :alt="deal.name" class="deal-image">
          <div class="deal-info">
            <h3 class="deal-name">{{ deal.name }}</h3>
            <p class="deal-price">¥{{ deal.price }}</p>
            <p class="deal-status">{{ deal.status }}</p>
          </div>
        </div>
      </div>
      
      <div class="no-deals" v-else>
        <p>您还没有爆料过商品，快来分享低价好物吧！</p>
      </div>
    </div>
  </div>
</template>

<script>
import { Search, Tabs, Tab, SwipeCell } from 'vant'
import DealProductCard from '@/components/DealProductCard.vue'

export default {
  name: 'Deals',
  components: {
    [Search.name]: Search,
    [Tabs.name]: Tabs,
    [Tab.name]: Tab,
    [SwipeCell.name]: SwipeCell,
    DealProductCard
  },
  data() {
    return {
      searchValue: '',
      activeCategory: 'selected',
      // 模拟数据
      dailyProducts: [
        { id: 1, name: '特价商品1', price: 9.9, originalPrice: 19.9, image: 'https://picsum.photos/200/200?random=1' },
        { id: 2, name: '特价商品2', price: 19.9, originalPrice: 39.9, image: 'https://picsum.photos/200/200?random=2' },
        { id: 3, name: '特价商品3', price: 29.9, originalPrice: 59.9, image: 'https://picsum.photos/200/200?random=3' }
      ],
      selectedProducts: [
        { id: 4, name: '精选商品1', price: 15.9, originalPrice: 29.9, image: 'https://picsum.photos/200/200?random=4' },
        { id: 5, name: '精选商品2', price: 25.9, originalPrice: 49.9, image: 'https://picsum.photos/200/200?random=5' }
      ],
      hot24hProducts: [
        { id: 6, name: '24h热门1', price: 12.9, originalPrice: 24.9, image: 'https://picsum.photos/200/200?random=6' },
        { id: 7, name: '24h热门2', price: 22.9, originalPrice: 44.9, image: 'https://picsum.photos/200/200?random=7' }
      ],
      hot3hProducts: [
        { id: 8, name: '3h热门1', price: 9.9, originalPrice: 19.9, image: 'https://picsum.photos/200/200?random=8' },
        { id: 9, name: '3h热门2', price: 19.9, originalPrice: 39.9, image: 'https://picsum.photos/200/200?random=9' }
      ],
      promotionProducts: [
        { id: 10, name: '促销商品1', price: 18.9, originalPrice: 36.9, image: 'https://picsum.photos/200/200?random=10' },
        { id: 11, name: '促销商品2', price: 28.9, originalPrice: 56.9, image: 'https://picsum.photos/200/200?random=11' }
      ],
      foodProducts: [
        { id: 12, name: '食品1', price: 14.9, originalPrice: 27.9, image: 'https://picsum.photos/200/200?random=12' },
        { id: 13, name: '食品2', price: 24.9, originalPrice: 47.9, image: 'https://picsum.photos/200/200?random=13' }
      ],
      homeGoodsProducts: [
        { id: 14, name: '居家用品1', price: 16.9, originalPrice: 32.9, image: 'https://picsum.photos/200/200?random=14' },
        { id: 15, name: '居家用品2', price: 26.9, originalPrice: 52.9, image: 'https://picsum.photos/200/200?random=15' }
      ],
      myDeals: []
    }
  },
  methods: {
    onSearch(value) {
      this.$toast(`搜索: ${value}`)
      // 这里可以添加搜索逻辑
    },
    viewAllDeals() {
      // 查看全部特价商品
      this.$toast('查看全部特价商品')
    },
    viewProduct(id) {
      // 查看商品详情
      this.$router.push(`/product/${id}`)
    },
    addDeal() {
      // 添加爆料商品
      this.$toast('添加爆料商品')
      
      // 模拟添加一个爆料商品
      const newDeal = {
        id: this.myDeals.length + 1,
        name: `爆料商品${this.myDeals.length + 1}`,
        price: 9.9,
        image: 'https://picsum.photos/200/200?random=' + (this.myDeals.length + 16),
        status: '待审核'
      }
      
      this.myDeals.push(newDeal)
    }
  }
}
</script>

<style lang="stylus" scoped>
.deals-page
  padding-bottom: 60px
  
.search-container
  padding: 10px
  
.daily-deals
  padding: 10px
  margin-bottom: 10px
  background-color: white
  
  .daily-deals-header
    display: flex
    justify-content: space-between
    align-items: center
    margin-bottom: 15px
    
    h2
      font-size: 18px
      font-weight: bold
      
    .view-all
      background-color: #ff4444
      color: white
      border: none
      padding: 5px 10px
      border-radius: 4px
      font-size: 14px
      
  .daily-deals-list
    display: flex
    overflow-x: auto
    
    .deal-product-card
      min-width: 150px
      margin-right: 15px
      
      .product-image
        width: 150px
        height: 150px

          
.category-tabs
  background-color: white
  margin-bottom: 10px
  
  .category-products
    padding: 10px
    display: flex
    flex-wrap: wrap
    justify-content: space-between
    
    .deal-product-card
      width: 48%
      margin-bottom: 15px
          
.my-deals
  padding: 10px
  background-color: white
  
  .my-deals-header
    display: flex
    justify-content: space-between
    align-items: center
    margin-bottom: 15px
    
    h2
      font-size: 18px
      font-weight: bold
      
    .add-deal
      background-color: #00cc00
      color: white
      border: none
      padding: 8px 15px
      border-radius: 4px
      font-size: 14px
      
  .my-deals-list
    .deal-item
      display: flex
      margin-bottom: 15px
      cursor: pointer
      
      .deal-image
        width: 100px
        height: 100px
        object-fit: cover
        border-radius: 8px
        margin-right: 15px
        
      .deal-info
        flex: 1
        
        .deal-name
          font-size: 16px
          margin-bottom: 10px
          
        .deal-price
          font-size: 18px
          color: #ff4444
          font-weight: bold
          margin-bottom: 5px
          
        .deal-status
          font-size: 14px
          color: #0066ff
          
  .no-deals
    text-align: center
    padding: 40px 20px
    color: #999
    font-size: 16px
</style>