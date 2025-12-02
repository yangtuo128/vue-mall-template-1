<template>
  <div class="deal-product-card" @click="viewProduct">
    <img :src="product.image" :alt="product.name" class="product-image">
    <div class="product-info">
      <h3 class="product-name">{{ product.name }}</h3>
      <p class="product-price">¥{{ product.price }}</p>
      <p class="product-original-price">¥{{ product.originalPrice }}</p>
    </div>
  </div>
</template>

<script>
export default {
  name: 'DealProductCard',
  props: {
    product: {
      type: Object,
      required: true
    }
  },
  methods: {
    viewProduct() {
      this.$emit('view-product', this.product.id)
    }
  }
}
</script>

<style lang="stylus" scoped>
.deal-product-card
  cursor: pointer
  
  .product-image
    width: 100%
    height: 180px
    object-fit: cover
    border-radius: 8px
    
  .product-info
    margin-top: 10px
    
    .product-name
      font-size: 14px
      margin-bottom: 5px
      overflow: hidden
      text-overflow: ellipsis
      display: -webkit-box
      -webkit-line-clamp: 2
      -webkit-box-orient: vertical
      
    .product-price
      font-size: 16px
      color: #ff4444
      font-weight: bold
      margin-bottom: 2px
      
    .product-original-price
      font-size: 12px
      color: #999
      text-decoration: line-through
</style>