<template>
  <div class="orgTreeList">
    <div class="listTitle">LED照明设备列表</div>
    <div class="tree-wrap">
      <tree @click="click"></tree>
    </div>
    <i class="fa fa-chevron-left" aria-hidden="true" @click="close"></i>
  </div>
</template>

<script>
import $ from 'jquery'
import tree from './tree.vue'
export default {
  components: { tree },
  props: ['selectPhone'],
  created () {
    this.$nextTick(function () {
    })
  },
  watch: {
  },
  methods: {
    close () {
      $('.orgTreeList').removeClass('treeListShow').addClass('treeListHide')
      console.log('点击了:返回树箭头，树缩回')
      this.$store.dispatch('treeListOpenedState', 0)
      var contentWidth = $(window).width()
      $('.content').css('left', 0)
      $('.content').width(contentWidth - 10)
    },
    removeAll () {
      $('#end').html('')
    },
    click () {
      this.$emit('refresh')
    }
  }
}
</script>

<style type="text/scss" rel="stylesheet/scss" lang="scss">
.orgTreeList {
  width: 220px;
  display: flex;
  flex-direction: column;
  background: #0b1229;
  border: 1px solid #00ffff;
  position: relative;

  .listTitle {
    height: 36px;
    line-height: 36px;
    text-align: center;
    color: #00ffff;
    font-weight: bold;
    flex-shrink: 0;
  }

  .tree-wrap {
    max-height: calc(100vh - 120px);
    overflow-y: auto;
    min-height: 0;
  }

  .fa-chevron-left {
    position: absolute;
    right: -12px;
    top: 50%;
    transform: translateY(-50%);
    color: #00ffff;
    background: #0b1229;
    border: 1px solid #00ffff;
    width: 22px;
    height: 44px;
    display: flex;
    align-items: center;
    justify-content: center;
    cursor: pointer;
  }

  .tree-wrap::-webkit-scrollbar {
    width: 8px;
  }
  .tree-wrap::-webkit-scrollbar-track {
    background: rgba(0, 22, 45, 0.45);
    border-radius: 4px;
  }
  .tree-wrap::-webkit-scrollbar-thumb {
    background: #00ffff;
    border-radius: 4px;
    box-shadow: 0 0 7px rgba(0, 255, 255, 0.55);
  }
  .tree-wrap::-webkit-scrollbar-thumb:hover {
    background: #70ffff;
    box-shadow: 0 0 12px rgba(0, 255, 255, 0.85);
  }
}
</style>
