<template>
  <div class="screen-page" :class="{ 'screen-full': isFullScreen }">
    <!-- 顶部导航 -->
    <div class="top-bar">
      <div class="top-left">
        <span class="user-label">用户：</span>
        <span class="user-val">{{ get_user_info.user.username || '--' }}</span>
        <span class="tenant-label">租户：</span>
        <span class="tenant-val">{{ get_user_info.user.fullname || '--' }}</span>
      </div>
      <div class="top-title">LED智慧照明管理平台</div>
      <div class="top-right">
        <button class="btn" @click="refreshAll">刷新</button>
        <button class="btn" @click="toggleFullScreen">{{ isFullScreen ? '退出全屏' : '全屏' }}</button>
        <button class="btn" :style="{background: onlyMapMode ? '#00c48c' : '#00ffff'}" @click="switchOnlyMap">
          {{ onlyMapMode ? '退出全地图' : '全地图' }}
        </button>
        <button class="btn" @click="openOperLog">日志</button>
      </div>
    </div>

    <!-- 内容区 -->
    <div class="content-screen">
      <!-- 左侧 -->
      <div class="left-box" v-show="!onlyMapMode">
        <dv-border-box-1 class="panel">
          <div class="panel-title"> 总览 </div>
          <div class="stat-grid">
            <div class="stat-card">
              <div class="num">0.23</div>
              <div class="unit">(kW)</div>
              <div class="label">总功率</div>
            </div>
            <div class="stat-card">
              <div class="num">90.68</div>
              <div class="unit">(kWh)</div>
              <div class="label">总累计消耗</div>
            </div>
            <div class="stat-card">
              <div class="num">90.68</div>
              <div class="unit">(kWh)</div>
              <div class="label">今年累计消耗</div>
            </div>
            <div class="stat-card">
              <div class="num">100</div>
              <div class="unit"></div>
              <div class="label">部署站点</div>
            </div>
          </div>
        </dv-border-box-1>

        <dv-border-box-1 class="panel m-top">
          <div class="panel-title"> 能耗 </div>
          <div class="date-box">
            <span>日期</span>
            <input type="month" v-model="month" class="input-month" />
          </div>
          <div class="chart-title">2026年6月每日有功电耗</div>
          <div ref="chartLine" class="chart"></div>
        </dv-border-box-1>
      </div>

            <!-- 中间地图 -->
      <div ref="amap" class="center-box">
        <dv-border-box-1 class="panel map-panel">
          <div class="map-wrapper">
            <!-- 地图容器：只放地图，高德初始化会清空这里 -->
            <div id="container" class="map-box" @click="closeSearchDropdown"></div>

            <!-- UI 覆盖层：与地图完全重合，不会被高德清空 -->
            <div class="map-ui-overlay">
              <div class="map-search-wrap">
                <el-input
                  v-model="searchKey"
                  placeholder="搜索:设备ID/名称"
                  clearable
                  prefix-icon="el-icon-search"
                  @input="handleSearch"
                  @focus="onSearchFocus"
                  @blur="hideDropdownTimer"
                  @mousedown.prevent
                ></el-input>
                <div v-if="showDropdown && totalResult.length" class="search-dropdown-panel">
                  <div v-if="matchDeviceList.length" class="dropdown-group-title">设备点位</div>
                  <div
                    v-for="dev in matchDeviceList"
                    :key="dev.id"
                    class="dropdown-item device-item"
                    @click="selectDeviceItem(dev)"
                  >
                    <div class="item-name">{{ dev.name || '未命名点位' }}</div>
                    <div class="item-desc">
                      ID：{{ dev.id }}｜
                      <span :style="{color: dev.devChannelOnline === 'online' ? '#39ff5e' : '#ff4444'}">
                        {{ dev.devChannelOnline === 'online' ? '在线' : '离线' }}
                      </span>
                   <span style="white-space: nowrap; margin-left:8px;">
                    <el-tooltip
                      content="点击进入设备面板"
                      placement="top-start"
                      popper-class="device-panel-tip"
                    >
                      <el-button
                        size="mini"
                        type="primary"
                        class="quick-panel-btn"
                        style="padding:0 4px;height:20px;font-size:11px;"
                        @click.stop="openDevicePanel(dev.id)"
                        @dblclick.stop="openDevicePanel(dev.id)"
                      >
                        设备控制面板
                      </el-button>
                    </el-tooltip>
                  </span>

                    </div>
                  </div>
                  <div v-if="matchPoiList.length" class="dropdown-group-title">地理位置</div>
                  <div
                    v-for="poi in matchPoiList"
                    :key="poi.id"
                    class="dropdown-item poi-item"
                    @click="selectPoiItem(poi)"
                  >
                    <div class="item-name">{{ poi.name }}</div>
                    <div class="item-desc">{{ poi.district }}{{ poi.address }}</div>
                  </div>
                </div>
              </div>

              <div style="position:absolute;top:60px;right:14px;z-index:1002;">
                <button class="map-top-btn" @click="goDefaultCenter" title="定位到地图中心点">
                  <svg width="20" height="20" viewBox="0 0 24 24" fill="white" style="margin-right:5px;vertical-align:middle;flex-shrink:0;">
                    <path d="M12 2C8 2 5 6 5 12c0 4 4 9 7 11 3-2 7-7 7-11 0-6-3-10-7-10zm0 14a3 3 0 110-6 3 3 0 010 6z"/>
                  </svg>
                  地图中心
                </button>
              </div>

              <div style="position:absolute;top:98px;right:14px;z-index:1002;">
                <button v-if="checkBtn('mainpanel')" class="map-top-btn" @click="showMainPanel = true" title="打开照明总控面板">
                  <svg width="20" height="20" viewBox="0 0 24 24" fill="white" style="margin-right:5px;vertical-align:middle;flex-shrink:0;">
                    <path d="M12 2a6 6 0 00-6 6c0 2.3 1.19 4.47 3 5.74V17a1 1 0 001 1h6a1 1 0 001-1v-2.26c1.81-1.27 3-3.36 3-5.74a6 6 0 00-6-6zm0 12a5 5 0 01-5-5 5 5 0 015-5 5 5 0 015 5 5 5 0 01-5 5zm-1 4h2v2h-2v-2zm0 3h2v1h-2v-1z"/>
                  </svg>
                  总控面板
                </button>
              </div>

              <div class="map-tool-bar" v-if="hasPointEditPerm">
                <button class="tool-btn" :class="{active: drawPointMode}" @click="toggleDrawMode">
                  {{ drawPointMode ? '关闭打点' : '开启点位配置' }}
                </button>
                <button class="tool-btn clear-btn" @click="clearAllManualPoint">清空点位</button>
                <button class="tool-btn save-btn" @click="saveAllPoints">批量保存点位</button>
                <button class="tool-btn" @click="locatePoint">定位点位</button>
              </div>

              <div class="map-point-list" v-if="manualPointList.length > 0">
                <div class="list-title">已添加点位({{manualPointList.length}})</div>
                <div v-for="(item, idx) in manualPointList" :key="idx" class="point-item">
                  <span @click="locatePointByIndex(idx)" style="cursor:pointer;" title="鼠标点击，定位该点位">
                    {{idx+1}} | {{item.name}} | {{item.type || '未分类'}} | {{item.id}} GCJ:{{item.lng}},{{item.lat}}
                  </span>
                  <button class="tool-btn" style="background-color:#0099ff; color:#fff; border:none; border-radius:3px;" @click="locatePointByIndex(idx)">定位</button>
                  <button class="tool-btn" style="background-color:#ff4444; color:#fff; border:none; border-radius:3px;" @click="removePoint(idx)">删除</button>
                </div>
              </div>
            </div>
          </div>
        </dv-border-box-1>
      </div>

      <div class="right-box" v-show="!onlyMapMode">
  <dv-border-box-1 class="panel">
    <div class="panel-title">设备</div>
    <div class="tab-bar">
      <div
        class="tab-item"
        :class="{active: activeDeviceTab === '直流柜'}"
        @click="activeDeviceTab = '直流柜'"
      >直流柜</div>
      <div
        class="tab-item"
        :class="{active: activeDeviceTab === '4G-DTU'}"
        @click="activeDeviceTab = '4G-DTU'"
      >4G-DTU</div>
    </div>

    <!-- 直流柜 -->
    <div v-show="activeDeviceTab === '直流柜'" class="scroll-wrap">
      <el-input
        type="text"
        class="search-input"
        placeholder="搜索名称/ID"
        v-model="deviceSearch"
        clearable
        prefix-icon="el-icon-search"
      />
      <table class="device-table">
        <thead>
          <tr>
            <th>序号</th>
            <th>点位名称</th>
            <th>点位ID</th>
            <th>状态</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="(item, idx) in tableList" :key="item.id" @click="handleClickRow(item.id)" @dblclick="openDevicePanel(item.id)">
            <td>{{ idx + 1 }}</td>
            <td>{{ item.name || "未命名" }}</td>
            <td>{{ item.id }}</td>
            <td :class="item.devChannelOnline === 'online' ? 'online' : item.devChannelOnline === 'unknown' ? 'unknown' : 'offline'">
              {{ item.devChannelOnline === 'online' ? '在线' : item.devChannelOnline === 'unknown' ? '身份异常' : '离线' }}
            </td>
          </tr>
          <tr v-if="tableList.length === 0">
            <td colspan="4">暂无点位数据</td>
          </tr>
        </tbody>
      </table>
    </div>

    <!-- 4G-DTU -->
    <div v-show="activeDeviceTab === '4G-DTU'" class="scroll-wrap">
      <el-input
        type="text"
        class="search-input"
        placeholder="搜索名称/ID"
        v-model="deviceSearch"
        clearable
        prefix-icon="el-icon-search"
      />
      <table class="device-table">
        <thead>
          <tr>
            <th>序号</th>
            <th>点位名称</th>
            <th>4G序列号</th>
            <th>状态</th>
          </tr>
        </thead>
        <tbody>
          <tr v-for="(item, idx) in fourGList" :key="item.id" @click="handleClickRow(item.id)" @dblclick="openDevicePanel(item.id)">
            <td>{{ idx + 1 }}</td>
            <td>{{ item.name || "未命名" }}</td>
            <td>{{ item.sn }}</td>
            <td :class="item.gpsChannelOnline === 'online' ? 'online' : item.gpsChannelOnline === 'unknown' ? 'unknown' : 'offline'">
              {{ item.gpsChannelOnline === 'online' ? '在线' : item.gpsChannelOnline === 'unknown' ? '身份异常' : '离线' }}
            </td>
          </tr>
          <tr v-if="fourGList.length === 0">
            <td colspan="4">暂无点位数据</td>
          </tr>
        </tbody>
      </table>
    </div>
  </dv-border-box-1>
</div>

      <DeviceControlPanel :visible.sync="showDevicePanel" :remoteId="remoteId" :devInfo="devInfo" :devStatusToPanel="devStatusToPanel"/>
      <MainControlPanel :visible="showMainPanel" @close="showMainPanel = false" />
      <OperLogPanel :visible.sync="operLogVisible" />
      <div class="point-mask" v-if="showPointDialog">
        <div class="point-dialog">
          <div class="dialog-header">新增点位</div>
          <div class="form-row"><label>归属区域：</label><input v-model="tempPoint.belong" placeholder="请输入归属区域" /></div>
          <div class="form-row">
            <label>点位类型：</label>
            <select v-model="tempPoint.type" class="point-type-select">
              <option value="">请选择点位类型</option>
              <option value="直流柜">直流柜</option>
              <option value="照度器">照度器</option>
              <option value="路灯">路灯</option>
            </select>
          </div>
          <div class="form-row"><label>点位名称：</label><input v-model="tempPoint.name" placeholder="请输入点位名称" /></div>
          <div class="form-row"><label>点位ID：</label><input v-model="tempPoint.id" placeholder="请输入唯一点位ID" /></div>
          <div class="dialog-btns">
            <button class="btn-cancel" @click="closePointDialog">取消</button>
            <button class="btn-confirm" @click="confirmAddPoint">确认添加</button>
          </div>
        </div>
      </div>
    </div>

    <div class="tip-mask" v-if="showTipModal" @click="showTipModal = false">
      <div class="tip-box">
        <p>{{ tipText }}</p>
        <button class="tip-btn">确定</button>
      </div>
    </div>
  </div>
</template>

<script>
import $ from 'jquery'
import { borderBox1 } from '@jiaminghi/data-view'
import * as echarts from 'echarts'
import DeviceControlPanel from './devicepanel.vue'
import MainControlPanel from './mainControlPanel.vue'
import OperLogPanel from './operLogPanel.vue'
import { getHeight } from '@/utils/height.js'
import { mapGetters } from 'vuex'
import { GET_USER_INFO } from '@/store/getters/type'

export default {
  name: 'Screen',
  components: { borderBox1, DeviceControlPanel, MainControlPanel, OperLogPanel },

  data () {
    return {
      nowTime: '',
      month: '',
      timer: null,
      map: null,
      marker: null,
      textLabel: null,
      deviceOnline: false,
      devStatusToPanel: 'offline',
      remoteId: '',
      devInfo: {},
      lastGps: null,
      showDevicePanel: false,
      showMainPanel: false,
      operLogVisible: false,
      isFullScreen: false,
      manualPointList: [],
      manualMarkers: [],
      drawPointMode: false,
      // userPermissions: [],
      showPointDialog: false,
      tempPoint: { belong: '', type: '', name: '', id: '', lng: '', lat: '', wgsLng: '', wgsLat: '' },
      dbGreenMarkers: [],
      deviceSearch: '',
      centerMarker: null,
      centerLabel: null,
      defaultLng: 116.331644,
      defaultLat: 40.043262,
      loginusertype: '',
      showTipModal: false,
      tipText: '',
      onlyMapMode: false,
      searchKey: '',
      showDropdown: false,
      placeSearch: null,
      matchDeviceList: [],
      matchPoiList: [],
      totalResult: [],
      dropdownTimer: null,
      instance: null,
      mapClickMap: null,
      mapDblClickMap: null,
      markerEventList: [],
      toolBar: null,
      globalHoverTimer: null,
      infoWinOpenTimers: [],
      manualClickInfoWins: [],
      treeDataTimer: null,
      activateTimer: null,
      switchMapTimer: null,
      isDestroyed: false,
      chartInstance: null,
      // Tab切换控制
      activeDeviceTab: '直流柜',
      // 两个Tab的搜索框
      deviceSearch1: '',
      deviceSearch2: '',
      // 音频解锁
      audioUnlocked: false
    }
  },

  computed: {
    ...mapGetters({
      get_user_info: GET_USER_INFO,
      TreeData: 'TreeData',
      updatePoint: 'updatePoint',
      btnList: 'getBtnList',
      deviceonoffline: 'deviceonoffline',
      gpschannelonoffline: 'gpschannelonoffline'
    }),
    hasPointEditPerm () { return this.userPermissions.includes('point:powered') },
    userPermissions () {
      const usertype = this.get_user_info && this.get_user_info.user && this.get_user_info.user.usertype
      const perms = []
      if (usertype <= 0) {
        perms.push('point:edit')
      } else {
        perms.push('device:read')
      }
      return perms
    },
    tableList () {
      const keyword = this.deviceSearch.trim().toLowerCase()
      return this.dbGreenMarkers.filter(row => {
        const name = String(row.name || '').toLowerCase()
        const id = String(row.id || '').toLowerCase()
        if (!keyword) return true
        return name.includes(keyword) || id.includes(keyword)
      })
    },
    fourGList () {
      const keyword = this.deviceSearch.trim().toLowerCase()
      return this.dbGreenMarkers.filter(row => {
        const name = String(row.name || '').toLowerCase()
        const sn = String(row.sn || '').toLowerCase()
        if (!keyword) return true
        return name.includes(keyword) || sn.includes(keyword)
      })
    }
  },

  watch: {
    'TreeData': {
      handler (data) {
        console.log('[screen] has watched tree data id, label :=', data.catalogid, data.label)
        this.$nextTick(() => {
          if (data.stationtype === '1') {
            if (this.treeDataTimer) clearTimeout(this.treeDataTimer)
            this.treeDataTimer = setTimeout(() => this.handleClickRow(data.catalogid), 150)
          }
        })
      },
      deep: true
    },
    'updatePoint': {
      handler (data) {
        if (data.status === 'unknown') {
          console.warn('[screen] 未知设备store->updatePoint', data)
        } else {
          console.log('[screen] 合法设备store->updatePoint :=', data)
        }
        if (!data || !data.cid) return
        this.updateMapPointByID(data)
      },
      deep: true
    },
    'deviceonoffline': {
      handler (data) {
        console.log('[screen] store->deviceonoffline :=', data)
        if (!data || !data.cid) return
        // this.updateDeviceStatus(data)
        // 只找当前这一个marker，单点更新，不循环全部
        // console.log('[screen] store->deviceonoffline this.dbGreenMarkers:=', this.dbGreenMarkers)
        const targetMarker = this.dbGreenMarkers.find(m => m.id === data.cid)
        if (targetMarker) {
          targetMarker.online = (data.status === 'online')
          targetMarker.devChannelOnline = data.status
          // 同步更新devicepanel
          this.devStatusToPanel = data.status
          // ✏️【MODIFIED】图标只看业务通道状态，和GPS无关
          if (targetMarker.devChannelOnline === 'online') {
            targetMarker.marker.setIcon(targetMarker.greenIcon)
          } else {
            targetMarker.marker.setIcon(targetMarker.grayIcon)
          }
          console.log('[screen] deviceonoffline 在线状态改变，✅刷新地图图标，点位cid=', data.cid, data.status)
        }
      },
      deep: true
    },
    'gpschannelonoffline': {
      handler (data) {
        console.log('[screen] store->gpschannelonoffline :=', data)
        if (!data || !data.sn) return
        const targetMarker = this.dbGreenMarkers.find(m => m.sn === data.sn)
        if (!targetMarker) return

        // ✏️【MODIFIED】online：覆盖绑定的clientKey，直接更新状态
        if (data.status === 'online') {
          targetMarker._gpsClientKey = data.clientKey
          targetMarker.gpsChannelOnline = data.status
          // // ✏️【MODIFIED】图标只看业务通道状态，和GPS无关
          // if (targetMarker.devChannelOnline === 'online') {
          //   targetMarker.marker.setIcon(targetMarker.greenIcon)
          // } else {
          //   targetMarker.marker.setIcon(targetMarker.grayIcon)
          // }
          console.log('[screen] gps online，更新绑定clientKey=', data.clientKey, 'sn=', data.sn)
          return
        }

        // ✏️【MODIFIED】offline / unknown：校验clientKey，不一致直接丢弃
        if (targetMarker._gpsClientKey !== data.clientKey) {
          console.warn(`[✏️GPS前端过滤] SN:${data.sn} 旧连接离线消息丢弃，消息key:${data.clientKey},点位绑定key:${targetMarker._gpsClientKey}`)
          return
        }

        // ✏️【MODIFIED】key匹配，才更新离线
        targetMarker.gpsChannelOnline = data.status
        console.log('[screen] gpschannelonoffline 在线状态改变，点位sn=', data.sn, data.status)
      },
      deep: true
    }
  },

  created () {
    this.instance = this.$ajax.create({ baseURL: this.$appHost })
    this.$nextTick(() => {
      $('.orgTreeList').removeClass('treeListShow').addClass('treeListHide')
      getHeight()
      this.getHeightsWidths()
    })
    // this.loginusertype = this.get_user_info.user.usertype
    // console.log('当前登录的用户类型', this.get_user_info.user.username, this.loginusertype)
    // if (this.loginusertype <= 0) {
    //   this.userPermissions.push('point:edit')
    // } else {
    //   this.userPermissions.push('device:read')
    // }
  },

  mounted () {
    this.isDestroyed = false
    this.updateTime()
    this.initLineChart()
    this.timer = setInterval(() => this.updateTime(), 1000)
    this.initMap()
    // window.__screenResizeHandler = () => this.$nextTick(() => this.getHeightsWidths())
    // 20261125 del
    // window.__screenResizeHandler = () => {
    //   this.$nextTick(() => this.getHeightsWidths())
    //   // ====== 新增：识别F11原生全屏 ======
    //   this.checkBrowserNativeFull()
    // }
    // window.addEventListener('resize', window.__screenResizeHandler)
    // document.addEventListener('fullscreenchange', this.__fullscreenHandler = () => {
    //   if (!document.fullscreenElement) {
    //     this.isFullScreen = false
    //     this.$nextTick(() => {
    //       const fullBtn = document.querySelector('.top-right .btn:nth-child(2)')
    //       if (fullBtn) fullBtn.blur()
    //     })
    //   } else {
    //     this.isFullScreen = true
    //   }
    // })
    // 20261125 del end
    // 【MODIFIED】resize 回调：统一调用 syncFullState，不再用旧宽高判断
    window.__screenResizeHandler = () => {
      this.$nextTick(() => this.getHeightsWidths())
      this.syncFullState()
    }
    window.addEventListener('resize', window.__screenResizeHandler)

    // 【MODIFIED】fullscreenchange：只负责 JS 原生 API 全屏，先统一同步状态
    document.addEventListener('fullscreenchange', this.__fullscreenHandler = () => {
      this.syncFullState()
      if (!document.fullscreenElement) {
        this.$nextTick(() => {
          const fullBtn = document.querySelector('.top-right .btn:nth-child(2)')
          if (fullBtn) fullBtn.blur()
          // 和按钮退出逻辑保持一致：缩回左树 + 重算宽高
          $('.orgTreeList').removeClass('treeListShow')
          this.getHeightsWidths()
        })
      }
    })

    // 【MODIFIED-新增】F11 按键兜底同步（主识别仍走 resize 里的 syncFullState）
    this.__f11KeyHandler = (e) => {
      // if (e.key === 'F11') {
      //   this.$nextTick(() => this.syncFullState())
      // }
      if (e.code === 'F11') {
        e.preventDefault() // 阻止浏览器原生F11全屏
        this.toggleFullScreen() // 调用你页面大屏切换函数，统一逻辑
      }
    }
    document.addEventListener('keydown', this.__f11KeyHandler)
    // 音频解锁
    this.unlockAudioHandler = () => {
      if (this.audioUnlocked) return
      // 还没实例化就先创建
      if (!window.__alarmAudio) {
        window.__alarmAudio = new Audio('alarm.mp3')
        window.__voiceAudio = new Audio('restore.mp3')
      }
      const list = [window.__alarmAudio, window.__voiceAudio]
      list.forEach(a => {
        a.muted = true
        a.play().then(() => {
          a.pause()
          a.currentTime = 0
          a.muted = false
        }).catch(() => {})
      })
      this.audioUnlocked = true
      console.log('✅ 点击/按键解锁音频完成')
    }
    document.addEventListener('keydown', this.unlockAudioHandler)
    document.addEventListener('click', this.unlockAudioHandler)
  },

  beforeRouteLeave (to, from, next) { next() },

  beforeDestroy () {
    this.isDestroyed = true
    this.clearAllTimer()
    this.destroyMapInstance()
    // 安全销毁图表实例
    this.safeDisposeChart()
    // 移除图表专用的 resize 监听，防止内存泄漏
    if (this._chartResizeHandler) {
      window.removeEventListener('resize', this._chartResizeHandler)
      this._chartResizeHandler = null
    }
    window.removeEventListener('resize', window.__screenResizeHandler)
    delete window.__screenResizeHandler
    document.removeEventListener('fullscreenchange', this.__fullscreenHandler)
    this.__fullscreenHandler = null
    this.instance = null

    // 【MODIFIED-新增】移除 F11 兜底监听
    document.removeEventListener('keydown', this.__f11KeyHandler)
    this.__f11KeyHandler = null
    document.body.classList.remove('is-screen-full')
    if (document.fullscreenElement) document.exitFullscreen()

    document.removeEventListener('keydown', this.unlockAudioHandler)
    document.removeEventListener('click', this.unlockAudioHandler)
  },

  deactivated () {
    console.log('[screen] 路由离开/缓存失活，清理地图资源')
    this.clearAllTimer()
    this.showDropdown = false
    this.destroyMapInstance()
    // if (this.chartInstance) { this.chartInstance.dispose(); this.chartInstance = null }
    // 缓存失活时安全销毁图表，释放内存
    this.safeDisposeChart()
  },

  activated () {
    console.log('[screen] 切回大屏页面，重新初始化地图')
    this.$nextTick(() => {
      if (!this.map) this.initMap()
      else {
        if (this.activateTimer) clearTimeout(this.activateTimer)
        this.activateTimer = setTimeout(() => {
          if (this.map && typeof this.map.resize === 'function') this.map.resize()
        }, 150)
      }
    })
    // 关键：切回时重新初始化图表，防止 keep-alive 缓存导致图表空白
    this.initLineChart()
  },

  beforeRouteEnter (to, from, next) { next(async vm => {}) },

  sockets: {},

  methods: {
    checkBrowserNativeFull () {
      // 区分：JS API全屏（fullscreenElement存在） 和 F11浏览器原生全屏
      if (document.fullscreenElement) {
        // JS全屏，交给fullscreenchange控制，这里不覆盖
        return
      }
      // F11原生全屏判断条件：窗口宽高等于屏幕宽高
      const isF11Full = (window.innerHeight === screen.height && window.innerWidth === screen.width)
      // 只有状态不一样才赋值，防止无限循环
      if (this.isFullScreen !== isF11Full) {
        this.isFullScreen = isF11Full
      }
    },

    openOperLog () {
      this.operLogVisible = true
    },
    destroyAllMapOverlay () {
      this.infoWinOpenTimers.forEach(id => clearTimeout(id))
      this.infoWinOpenTimers = []
      if (this.globalHoverTimer) { clearTimeout(this.globalHoverTimer); this.globalHoverTimer = null }

      // 1、销毁数据库点位 —— 优先精确 off，fallback 到普通 off
      this.dbGreenMarkers.forEach(item => {
        if (item._handlers && item.marker) {
          item.marker.off('mouseover', item._handlers.mouseover)
          item.marker.off('mouseout', item._handlers.mouseout)
          item.marker.off('dblclick', item._handlers.dblclick)
        } else if (item.marker) {
          item.marker.off('mouseover')
          item.marker.off('mouseout')
          item.marker.off('dblclick')
        }
        if (item._handlers && item.mainInfoWin) {
          item.mainInfoWin.off('open', item._handlers.open)
        } else if (item.mainInfoWin) {
          item.mainInfoWin.off('open')
        }
        if (item._winDom) {
          item._winDom.onmouseenter = null
          item._winDom.onmouseleave = null
          const btn = item._winDom.querySelector('.device-panel-btn')
          if (btn) btn.onclick = null
          item._winDom = null
        }
        if (item.mainInfoWin) { item.mainInfoWin.close(); item.mainInfoWin = null }
        if (item.marker && this.map) this.map.remove(item.marker)
        if (item.label && this.map) this.map.remove(item.label)
        item.marker = null
        item.label = null
        item._handlers = null
        item.greenIcon = null
        item.grayIcon = null
      })
      this.dbGreenMarkers = []

      // 2、销毁手动点位
      this.manualClickInfoWins.forEach(win => win.close())
      this.manualClickInfoWins = []
      this.manualMarkers.forEach(item => {
        if (item.marker) {
          if (item._clickHandler) item.marker.off('click', item._clickHandler)
          if (item._hoverOverHandler) item.marker.off('mouseover', item._hoverOverHandler)
          if (item._hoverOutHandler) item.marker.off('mouseout', item._hoverOutHandler)
          if (this.map) this.map.remove(item.marker)
        }
        if (item.label && this.map) this.map.remove(item.label)
        item.marker = null
        item.label = null
        item._clickHandler = null
        item._hoverOverHandler = null
        item._hoverOutHandler = null
      })
      this.manualMarkers = []
      this.manualPointList = []

      // 3、中心点
      this.destroyCenterMarker()
      this.markerEventList = []
    },

    destroyMapInstance () {
      if (!this.map) return
      if (this.toolBar) { this.map.removeControl(this.toolBar); this.toolBar = null }
      if (this.mapClickMap) { this.map.off('click', this.mapClickMap); this.mapClickMap = null }
      if (this.mapDblClickMap) { this.map.off('dblclick', this.mapDblClickMap); this.mapDblClickMap = null }
      this.destroyAllMapOverlay()
      this.map.clearMap()
      this.map.off()
      this.map.destroy()
      // 清理高德可能挂在 window 上的内部引用
      if (window.AMap && window.AMap._map === this.map) delete window.AMap._map
      // const container = document.getElementById('container')
      // if (container) container.innerHTML = ''
      // 只移除高德地图残留的 DOM，保留 Vue 自定义 UI（搜索框、按钮等）
      const container = document.getElementById('container')
      if (container) {
        const amapContainer = container.querySelector('.amap-container')
        if (amapContainer) amapContainer.remove()
      }
      this.map = null
      this.placeSearch = null
    },

    clearAllTimer () {
      if (this.timer) { clearInterval(this.timer); this.timer = null }
      if (this.dropdownTimer) { clearTimeout(this.dropdownTimer); this.dropdownTimer = null }
      if (this.globalHoverTimer) { clearTimeout(this.globalHoverTimer); this.globalHoverTimer = null }
      this.infoWinOpenTimers.forEach(id => clearTimeout(id))
      this.infoWinOpenTimers = []
      if (this.treeDataTimer) { clearTimeout(this.treeDataTimer); this.treeDataTimer = null }
      if (this.activateTimer) { clearTimeout(this.activateTimer); this.activateTimer = null }
      if (this.switchMapTimer) { clearTimeout(this.switchMapTimer); this.switchMapTimer = null }
    },
    safeDisposeChart () {
      if (this.chartInstance) {
        if (!this.chartInstance.isDisposed()) {
          this.chartInstance.dispose()
        }
        this.chartInstance = null
      }
    },
    // refreshAll () { window.location.reload() },
    async refreshAll () {
      this.$message.info('正在刷新数据...')

      try {
        // 1. 清理所有地图覆盖物（保留地图实例和事件绑定）
        this.destroyAllMapOverlay()

        // 2. 重新加载数据库点位
        const deviceIcon = this.createDeviceIcon()
        await this.loadDbGreenPoints(deviceIcon)
        await this.loadDeviceStatus()
        await this.loadGpsChannelStatus()
        // 3. 重建中心标记
        this.createCenterMarker(this.defaultLng, this.defaultLat, '地图中心')

        // 4. 重新初始化图表
        this.initLineChart()

        this.$message.success('刷新成功')
      } catch (err) {
        console.error('刷新失败', err)
        this.$message.error('刷新失败，请检查网络或地图服务')
      }
    },
    async loadDeviceStatus () {
      const res = await this.instance({ url: '/api/tcp/devicelist', method: 'get' })
      console.log('【screen】读取的后台tcpserver在线设备列表/api/tcp/devicelist:', res.data)
      // 修改在线状态
      const list = res.data.list || []
      // 初始化：把接口返回的status同步到dbGreenMarkers的online
      this.dbGreenMarkers.forEach(marker => {
        const findDev = list.find(item => item.cid === marker.id)
        if (findDev) {
          marker.online = findDev.status === 'online'
          marker.devChannelOnline = findDev.status
          marker.sn = findDev.sn
          // ✏️【MODIFIED】初始化加载状态，同步切换marker图标
          if (marker.devChannelOnline === 'online') {
            marker.marker.setIcon(marker.greenIcon)
          } else {
            marker.marker.setIcon(marker.grayIcon)
          }
        }
      })
    },
    // 4G DTU sn 需要配置数据库，才是完备的，未完成，20261022
    async loadGpsChannelStatus () {
      const res = await this.instance({ url: '/api/tcp/gpschannellist', method: 'get' })
      console.log('【screen】读取的后台tcpserver在线GPS列表/api/tcp/gpschannellist:', res.data)
      // 修改在线状态
      const list = res.data.list || []
      // 初始化：把接口返回的status同步到dbGreenMarkers的online
      this.dbGreenMarkers.forEach(marker => {
        const findDev = list.find(item => item.sn === marker.sn) // 应该比较SN，因为存在只有GPS通道的情况,且要处理僵尸通道的问题
        if (findDev) {
          marker.gpsChannelOnline = findDev.gpsStatus
          marker.sn = findDev.sn
          // ✏️【MODIFIED】页面初始化，把接口返回的clientKey绑定到点位对象
          marker._gpsClientKey = findDev.clientKey
        }
      })
    },
    createDeviceIcon () {
      return new window.AMap.Icon({
        size: new window.AMap.Size(48, 64),
        image: 'data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iNDgiIGhlaWdodD0iNjQiIHZpZXdCb3g9IjAgMCA0OCA2NCIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KICA8cmVjdCB4PSIyIiB5PSIyIiB3aWR0aD0iNDQiIGhlaWdodD0iNjAiIHJ4PSI0IiBzdHJva2U9IiMwMGZmNjYiIHN0cm9rZS13aWR0aD0iMyIgZmlsbD0iIzBiMTIyOSIvPgogIDxyZWN0IHg9IjgiIHk9IjEwIiB3aWR0aD0iMzIiIGhlaWdodD0iMTIiIGZpbGw9IiMwMGZmNjYiLz4KICA8cGF0aCBkPSJNMjYgMzAgTDIyIDM4IEwyOCAzOCBMMjQgNDgiIHN0cm9rZT0iIzAwZmY2NiIgc3Ryb2tlLXdpZHRoPSI1IiBmaWxsPSJub25lIiBzdHJva2UtbGluZWNhcD0icm91bmQiLz4KICA8cmVjdCB4PSItNiIgeT0iMTQiIHdpZHRoPSI4IiBoZWlnaHQ9IjE2IiByeD0iMiIgc3Ryb2tlPSIjMDBmZjY2IiBzdHJva2Utd2lkdGg9IjIiIGZpbGw9Im5vbmUiLz4KICA8cmVjdCB4PSItNiIgeT0iMzgiIHdpZHRoPSI4IiBoZWlnaHQ9IjE2IiByeD0iMiIgc3Ryb2tlPSIjMDBmZjY2IiBzdHJva2Utd2lkdGg9IjIiIGZpbGw9Im5vbmUiLz4KPC9zdmc+',
        imageSize: new window.AMap.Size(48, 64)
      })
    },
    checkBtn (btnKey) { return this.btnList.includes('*') || this.btnList.includes(btnKey) },

    switchOnlyMap () {
      this.onlyMapMode = !this.onlyMapMode
      this.$nextTick(() => {
        if (this.switchMapTimer) clearTimeout(this.switchMapTimer)
        this.switchMapTimer = setTimeout(() => {
          if (this.map && typeof this.map.resize === 'function') this.map.resize()
          if (this.$refs.chartLine) {
            const chart = echarts.getInstanceByDom(this.$refs.chartLine)
            if (chart) chart.resize()
          }
        }, 150)
      })
    },

    showTip (msg) { this.tipText = msg; this.showTipModal = true },

    wgs84ToGcj02 (wgsLon, wgsLat) {
      const PI = 3.1415926535897932384626
      const a = 6378245.0
      const ee = 0.00669342162296594323
      const outOfChina = (lon, lat) => lon < 72.004 || lon > 137.8347 || lat < 0.8293 || lat > 55.8271
      if (outOfChina(wgsLon, wgsLat)) return [wgsLon, wgsLat]
      const transformLat = (x, y) => {
        let ret = -100.0 + 2.0 * x + 3.0 * y + 0.2 * y * y + 0.1 * x * y + 0.2 * Math.sqrt(Math.abs(x))
        ret += (20.0 * Math.sin(6.0 * x * PI) + 20.0 * Math.sin(2.0 * x * PI)) * 2.0 / 3.0
        ret += (20.0 * Math.sin(y * PI) + 40.0 * Math.sin(y / 3.0 * PI)) * 2.0 / 3.0
        ret += (160.0 * Math.sin(y / 12.0 * PI) + 320.0 * Math.sin(y * PI / 30.0)) * 2.0 / 3.0
        return ret
      }
      const transformLon = (x, y) => {
        let ret = 300.0 + x + 2.0 * y + 0.1 * x * x + 0.1 * x * y + 0.1 * Math.sqrt(Math.abs(x))
        ret += (20.0 * Math.sin(6.0 * x * PI) + 20.0 * Math.sin(2.0 * x * PI)) * 2.0 / 3.0
        ret += (20.0 * Math.sin(x * PI) + 40.0 * Math.sin(x / 3.0 * PI)) * 2.0 / 3.0
        ret += (150.0 * Math.sin(x / 12.0 * PI) + 300.0 * Math.sin(x / 30.0)) * 2.0 / 3.0
        return ret
      }
      let dLat = transformLat(wgsLon - 105.0, wgsLat - 35.0)
      let dLon = transformLon(wgsLon - 105.0, wgsLat - 35.0)
      const radLat = wgsLat / 180.0 * PI
      const magic = Math.sin(radLat)
      const magic2 = 1 - ee * magic * magic
      const sqrtMagic = Math.sqrt(magic2)
      dLat = (dLat * 180.0) / ((a * (1 - ee)) / (magic2 * sqrtMagic) * PI)
      dLon = (dLon * 180.0) / (a / sqrtMagic * Math.cos(radLat) * PI)
      return [wgsLon + dLon, wgsLat + dLat]
    },

    openDevicePanel (id) {
      const deviceItem = this.dbGreenMarkers.find(item => item.id === id)
      // if (deviceItem && deviceItem.devChannelOnline === 'online') {
      this.remoteId = id
      this.devInfo.id = deviceItem.id
      this.devInfo.name = deviceItem.name
      this.devInfo.sn = deviceItem.sn
      this.devInfo.online = deviceItem.online
      this.devInfo.devChannelOnline = deviceItem.devChannelOnline
      this.devInfo.gpsChannelOnline = deviceItem.gpsChannelOnline
      this.devInfo.gcjLat = deviceItem.gcjLat
      this.devInfo.gcjLng = deviceItem.gcjLng
      this.devInfo.devType = '直流柜'
      // 同步设备在线状态,如果为’‘，则置’offline‘
      this.devStatusToPanel = deviceItem.devChannelOnline
      if (this.devStatusToPanel === '') this.devStatusToPanel = 'offline'
      console.log('openDevicePanel传入的', this.devInfo)
      this.showDevicePanel = true
      // } else {
      //   this.showTip('该设备当前离线，无法打开设备控制面板！')
      // }
    },
    // ==========【MODIFIED】统一同步 isFullScreen：JS API 全屏 + F11 原生全屏 ==========
    syncFullState () {
      const full = !!document.fullscreenElement
      this.isFullScreen = full
      document.body.classList.toggle('is-screen-full', full)
    },

    // ==========【MODIFIED】大屏按钮：不再拦截 F11 提示，统一走 JS 标准全屏 API ==========
    async toggleFullScreen () {
      try {
        if (!document.fullscreenElement) {
          await document.documentElement.requestFullscreen()
        } else {
          // 关键：退出前先让左树先缩回，再退出全屏
          $('.orgTreeList').removeClass('treeListShow')
          this.getHeightsWidths()
          document.exitFullscreen()
        }
      } catch (err) {
        console.error('全屏失败：', err)
      }
    },
    // 20261125 del
    // async toggleFullScreen () {
    //   // 先判断：当前是F11原生全屏
    //   const isF11Full = (Math.abs(window.innerHeight - screen.height) <= 2 && Math.abs(window.innerWidth - screen.width) <= 2 && !document.fullscreenElement)
    //   if (isF11Full) {
    //     this.$message.warning('当前是浏览器F11原生全屏，请按F11退出！')
    //     return
    //   }
    //   try {
    //     if (!document.fullscreenElement) {
    //       await document.documentElement.requestFullscreen()
    //       this.isFullScreen = true
    //     } else {
    //       await document.exitFullscreen()
    //       this.isFullScreen = false
    //     }
    //   } catch (err) {
    //     console.error('全屏失败：', err)
    //   }
    // },
    // 20261125 del end
    // toggleFullScreen (e) {
    //   const targetDom = document.querySelector('.screen-page')
    //   if (!this.isFullScreen) {
    //     targetDom.requestFullscreen().catch(err => console.warn('全屏开启失败', err))
    //     this.isFullScreen = true
    //   } else {
    //     document.exitFullscreen()
    //     this.isFullScreen = false
    //   }
    //   e.target.blur()
    // },
    // async toggleFullScreen () {
    //   try {
    //     if (!document.fullscreenElement) {
    //       // 进入全屏（和F11效果一致）
    //       await document.documentElement.requestFullscreen()
    //       this.isFullScreen = true
    //     } else {
    //       // 退出全屏
    //       await document.exitFullscreen()
    //       this.isFullScreen = false
    //     }
    //   } catch (err) {
    //     console.error('全屏失败：', err)
    //   }
    //   // e.target.blur()
    // },
    // 大屏全屏按钮点击事件
    // handleFullScreen () {
    //   // 区分两种全屏：JSAPI全屏 / F11浏览器原生全屏
    //   if (document.fullscreenElement) {
    //     // 这是JS API进入的全屏，可以正常退出
    //     document.exitFullscreen()
    //     this.isFullScreen = false
    //   } else {
    //     // 重点：这里判断 —— 如果已经是F11全屏（浏览器全屏，但fullscreenElement为空）
    //     // 无法用JS退出，给提示；否则执行JS全屏
    //     const isBrowserF11Full = window.innerHeight === screen.height
    //     if (isBrowserF11Full) {
    //       this.$message.warning('当前是F11浏览器全屏，请先按F11退出，再使用大屏按钮')
    //       return
    //     }
    //     // 正常进入JS大屏全屏
    //     document.documentElement.requestFullscreen().then(() => {
    //       this.isFullScreen = true
    //     }).catch(err => {
    //       console.error('全屏失败', err)
    //     })
    //   }
    // },
    toggleDrawMode () {
      this.drawPointMode = !this.drawPointMode
      if (this.drawPointMode) this.showTip('已开启点位配置，点击地图任意位置弹出录入窗口')
    },
    clearAllManualPoint () {
      this.manualMarkers.forEach(item => {
        if (item.marker) {
          item.marker.off('mouseover')
          item.marker.off('mouseout')
          item.marker.off('click')
        }
        if (item.marker && this.map) this.map.remove(item.marker)
        if (item.label && this.map) this.map.remove(item.label)
        item.marker = null
        item.label = null
      })
      this.manualMarkers = []
      this.manualPointList = []
    },

    closePointDialog () {
      this.showPointDialog = false
      this.tempPoint = { belong: '', type: '', name: '', id: '', lng: '', lat: '', wgsLng: '', wgsLat: '' }
    },

    confirmAddPoint () {
      if (!this.tempPoint.belong || !this.tempPoint.name || !this.tempPoint.id) {
        this.showTip('归属、点位名称、ID不能为空！')
        return
      }
      this.addManualMarker(this.tempPoint)
      this.closePointDialog()
    },

    async initMap () {
      try {
        if (this.map) {
          this.destroyMapInstance()
          await new Promise(resolve => setTimeout(resolve, 50))
        }
        // const container = document.getElementById('container')
        // if (!container) { console.error('地图容器 #container 不存在'); return }
        // container.innerHTML = ''
        const container = document.getElementById('container')
        if (!container) { console.error('地图容器 #container 不存在'); return }

        // 防护：确保没有残留的高德地图 DOM，避免重复初始化报错
        const residual = container.querySelector('.amap-container')
        if (residual) residual.remove()

        const initLng = 116.331644
        const initLat = 40.043262
        this.map = new window.AMap.Map('container', { zoom: 12, center: [initLng, initLat], resizeEnable: true })

        window.AMap.plugin(['AMap.ToolBar', 'AMap.PlaceSearch'], () => {
          if (this.isDestroyed) return
          this.toolBar = new window.AMap.ToolBar({ position: 'LT', searchBar: false, autoShow: true })
          this.map.addControl(this.toolBar)
          this.placeSearch = new window.AMap.PlaceSearch({ city: '北京', pageSize: 8 })
        })
        const deviceIcon = this.createDeviceIcon()
        // const deviceIcon = new window.AMap.Icon({
        //   size: new window.AMap.Size(48, 64),
        //   image: 'data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iNDgiIGhlaWdodD0iNjQiIHZpZXdCb3g9IjAgMCA0OCA2NCIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KICA8cmVjdCB4PSIyIiB5PSIyIiB3aWR0aD0iNDQiIGhlaWdodD0iNjAiIHJ4PSI0IiBzdHJva2U9IiMwMGZmNjYiIHN0cm9rZS13aWR0aD0iMyIgZmlsbD0iIzBiMTIyOSIvPgogIDxyZWN0IHg9IjgiIHk9IjEwIiB3aWR0aD0iMzIiIGhlaWdodD0iMTIiIGZpbGw9IiMwMGZmNjYiLz4KICA8cGF0aCBkPSJNMjYgMzAgTDIyIDM4IEwyOCAzOCBMMjQgNDgiIHN0cm9rZT0iIzAwZmY2NiIgc3Ryb2tlLXdpZHRoPSI1IiBmaWxsPSJub25lIiBzdHJva2UtbGluZWNhcD0icm91bmQiLz4KICA8cmVjdCB4PSItNiIgeT0iMTQiIHdpZHRoPSI4IiBoZWlnaHQ9IjE2IiByeD0iMiIgc3Ryb2tlPSIjMDBmZjY2IiBzdHJva2Utd2lkdGg9IjIiIGZpbGw9Im5vbmUiLz4KICA8cmVjdCB4PSItNiIgeT0iMzgiIHdpZHRoPSI4IiBoZWlnaHQ9IjE2IiByeD0iMiIgc3Ryb2tlPSIjMDBmZjY2IiBzdHJva2Utd2lkdGg9IjIiIGZpbGw9Im5vbmUiLz4KPC9zdmc+',
        //   imageSize: new window.AMap.Size(48, 64)
        // })

        await this.loadDbGreenPoints(deviceIcon)
        await this.loadDeviceStatus()
        await this.loadGpsChannelStatus() // 须改进
        if (this.isDestroyed) return

        this.createCenterMarker(this.defaultLng, this.defaultLat, '地图中心')

        this.mapClickMap = (e) => {
          if (!this.drawPointMode) return
          const rawLng = e.lnglat.lng.toFixed(6)
          const rawLat = e.lnglat.lat.toFixed(6)
          const [wgsLng, wgsLat] = this.gcj02ToWgs84(rawLng, rawLat)
          this.tempPoint.lng = rawLng
          this.tempPoint.lat = rawLat
          this.tempPoint.wgsLng = wgsLng.toFixed(6)
          this.tempPoint.wgsLat = wgsLat.toFixed(6)
          this.showPointDialog = true
        }
        this.map.on('click', this.mapClickMap)

        this.mapDblClickMap = (e) => {
          const lng = e.lnglat.lng
          const lat = e.lnglat.lat
          const [gcjL, gcjLa] = this.wgs84ToGcj02(lng, lat)
          console.log('双击点位GCJ02:', gcjL, gcjLa)
        }
        this.map.on('dblclick', this.mapDblClickMap)
      } catch (err) {
        console.warn('地图加载失败', err)
      }
    },

    async loadDbGreenPoints (greenIcon) {
      if (this.globalHoverTimer) { clearTimeout(this.globalHoverTimer); this.globalHoverTimer = null }
      try {
        const grayIcon = new window.AMap.Icon({
          size: new window.AMap.Size(48, 64),
          image: 'data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iNDgiIGhlaWdodD0iNjQiIHZpZXdCb3g9IjAgMCA0OCA2NCIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KICA8cmVjdCB4PSIyIiB5PSIyIiB3aWR0aD0iNDQiIGhlaWdodD0iNjAiIHJ4PSI0IiBzdHJva2U9IiM5OTk5OTkiIHN0cm9rZS13aWR0aD0iMyIgZmlsbD0iIzFiMTIyOSIvPgogIDxyZWN0IHg9IjgiIHk9IjEwIiB3aWR0aD0iMzIiIGhlaWdodD0iMTIiIGZpbGw9IiM5OTk5OTkiLz4KICA8cGF0aCBkPSJNMjYgMzAgTDIyIDM4IEwyOCAzOCBMMjQgNDgiIHN0cm9rZT0iIzY2NjY2NiIgc3Ryb2tlLXdpZHRoPSI1IiBmaWxsPSJub25lIiBzdHJva2UtbGluZWNhcD0icm91bmQiLz4KICA8cmVjdCB4PSItNiIgeT0iMTQiIHdpZHRoPSI4IiBoZWlnaHQ9IjE2IiByeD0iMiIgc3Ryb2tlPSIjOTk5OTk5IiBzdHJva2Utd2lkdGg9IjIiIGZpbGw9Im5vbmUiLz4KICA8cmVjdCB4PSItNiIgeT0iMzgiIHdpZHRoPSI4IiBoZWlnaHQ9IjE2IiByeD0iMiIgc3Ryb2tlPSIjOTk5OTk5IiBzdHJva2Utd2lkdGg9IjIiIGZpbGw9Im5vbmUiLz4KPC9zdmc+',
          imageSize: new window.AMap.Size(48, 64)
        })

        // 清理旧数据 —— 优先精确 off
        this.dbGreenMarkers.forEach(item => {
          if (item._handlers && item.marker) {
            item.marker.off('mouseover', item._handlers.mouseover)
            item.marker.off('mouseout', item._handlers.mouseout)
            item.marker.off('dblclick', item._handlers.dblclick)
          } else if (item.marker) {
            item.marker.off('mouseover')
            item.marker.off('mouseout')
            item.marker.off('dblclick')
          }
          if (item._handlers && item.mainInfoWin) {
            item.mainInfoWin.off('open', item._handlers.open)
          } else if (item.mainInfoWin) {
            item.mainInfoWin.off('open')
          }
          if (item.marker && this.map) this.map.remove(item.marker)
          if (item.label && this.map) this.map.remove(item.label)
          item.marker = null
          item.label = null
          item.mainInfoWin = null
        })
        this.dbGreenMarkers = []

        let items = {}
        items.usertype = this.get_user_info.user.usertype
        items.userorg = this.get_user_info.user.userorg

        const res = await this.instance({ url: '/localrelative', method: 'post', data: items })
        console.log('【screen】读取的数据库/localrelative:', res.data)

        const dbPoints0 = res.data || []
        const dbPoints = dbPoints0.filter(row => row.stationtype === '1')
        console.log('【screen】显示的地图点位:', dbPoints)

        dbPoints.forEach(row => {
          let gcjLng = row.gcjlng
          let gcjLat = row.gcjlat
          let gpsLng, gpsLat

          if (!gcjLng || !gcjLat) {
            gpsLng = Number(row.gpslng)
            gpsLat = Number(row.gpslat)
            if (!gpsLng || !gpsLat) return
            const [gcjL, gcjLa] = this.wgs84ToGcj02(gpsLng, gpsLat)
            gcjLng = gcjL
            gcjLat = gcjLa
            console.log('【screen】配置了GPS，无高德点位数据:', gcjLng, gcjLat)
          }

          const pos = [parseFloat(gcjLng), parseFloat(gcjLat)]
          const marker = new window.AMap.Marker({ position: pos, icon: grayIcon })
          const textLabel = new window.AMap.Text({
            position: pos,
            text: row.label || '点位',
            offset: new window.AMap.Pixel(16, -45),
            style: { color: '#00ff66', fontSize: '18px', fontWeight: 'bold', textShadow: '0 0 3px #000, 0 0 8px #00ff66, 0 0 12px #00ff66', background: 'transparent', border: 'none', whiteSpace: 'nowrap' }
          })

          const infoContent = `
            <div style="width:230px;color:#fff;background:rgba(0,20,40,0.9);padding:8px 10px;border:1px solid #00ffff;border-radius:4px;font-size:13px;line-height:1.6;">
              <div>ID：${row.catalogid}</div>
              <div>名称：${row.label || ''}</div>
              <div>类型：${row.protocoltype || ''}</div>
              <div>直流柜状态：<span class="status-dev">--</span></div>
              <div>4G-DTU状态：<span class="status-gps">--</span></div>
              <div>GCJ经纬度：${gcjLng},${gcjLat}</div>
              <div>WGS经纬度：${row.gpslng || ''},${row.gpslat || ''}</div>
              <button class="device-panel-btn" data-cid="${row.catalogid}" style="width:100%;height:32px;margin-top:10px;border:none;border-radius:4px;background:#0a78ff;color:#fff;font-size:13px;cursor:pointer;pointer-events:auto;">设备控制面板</button>
            </div>
          `

          const mainInfoWin = new window.AMap.InfoWindow({
            content: infoContent,
            offset: new window.AMap.Pixel(0, -55),
            anchor: 'bottom-center',
            isCustom: true,
            closeWhenClickMap: false
          })

          this.map.add(marker)
          this.map.add(textLabel)

          // 用普通对象存储可观察属性，AMap 对象用 defineProperty 设为不可枚举，阻止 Vue 深度劫持
          const item = {
            sn: row.dtusn,
            id: row.catalogid,
            name: row.label,
            gcjLng,
            gcjLat,
            online: false,
            devChannelOnline: '',
            gpsChannelOnline: '',
            // ✏️【MODIFIED】预留GPS连接key，用来校验离线消息
            _gpsClientKey: null,
            _handlers: {},
            _winDom: null
          }

          Object.defineProperty(item, 'marker', { value: marker, enumerable: false, writable: true, configurable: true })
          Object.defineProperty(item, 'label', { value: textLabel, enumerable: false, writable: true, configurable: true })
          Object.defineProperty(item, 'mainInfoWin', { value: mainInfoWin, enumerable: false, writable: true, configurable: true })
          Object.defineProperty(item, 'greenIcon', { value: greenIcon, enumerable: false, writable: true, configurable: true })
          Object.defineProperty(item, 'grayIcon', { value: grayIcon, enumerable: false, writable: true, configurable: true })

          // 命名函数绑定事件
          item._handlers.mouseover = () => {
            if (this.globalHoverTimer) { clearTimeout(this.globalHoverTimer); this.globalHoverTimer = null }
            if (this.isDestroyed) return
            mainInfoWin.open(this.map, marker.getPosition())
          }
          item._handlers.mouseout = () => {
            this.globalHoverTimer = setTimeout(() => {
              if (!this.isDestroyed) mainInfoWin.close()
              this.globalHoverTimer = null
            }, 500)
          }
          item._handlers.dblclick = () => {
            if (this.isDestroyed) return
            const target = this.dbGreenMarkers.find(d => d.id === row.catalogid)
            if (!target || !target.devChannelOnline === 'online') {
              this.showTip('设备离线，无法打开面板')
              return
            }
            this.remoteId = row.catalogid
            this.openDevicePanel(row.catalogid)
          }

          marker.on('mouseover', item._handlers.mouseover)
          marker.on('mouseout', item._handlers.mouseout)
          marker.on('dblclick', item._handlers.dblclick)

          // item._handlers.open = () => {
          //   const timerId = setTimeout(() => {
          //     if (this.isDestroyed) return
          //     const winDom = mainInfoWin.getContentDom()
          //     if (!winDom) return
          //     item._winDom = winDom
          //     winDom.onmouseenter = () => {
          //       if (this.globalHoverTimer) { clearTimeout(this.globalHoverTimer); this.globalHoverTimer = null }
          //     }
          //     winDom.onmouseleave = () => {
          //       this.globalHoverTimer = setTimeout(() => {
          //         if (!this.isDestroyed) mainInfoWin.close()
          //         this.globalHoverTimer = null
          //       }, 500)
          //     }
          //     const btn = winDom.querySelector('.device-panel-btn')
          //     if (btn) {
          //       btn.onclick = (e) => {
          //         e.stopPropagation()
          //         mainInfoWin.close()
          //         if (!this.isDestroyed) this.openDevicePanel(row.catalogid)
          //       }
          //     }
          //   }, 150)
          //   this.infoWinOpenTimers.push(timerId)
          // }
          item._handlers.open = () => {
            const timerId = setTimeout(() => {
              if (this.isDestroyed) return
              const winDom = mainInfoWin.getContentDom()
              if (!winDom) return
              item._winDom = winDom
              winDom.onmouseenter = () => {
                if (this.globalHoverTimer) { clearTimeout(this.globalHoverTimer); this.globalHoverTimer = null }
              }
              winDom.onmouseleave = () => {
                this.globalHoverTimer = setTimeout(() => {
                  if (!this.isDestroyed) mainInfoWin.close()
                  this.globalHoverTimer = null
                }, 500)
              }
              // ✏️【MODIFIED】动态填充状态
              const devSpan = winDom.querySelector('.status-dev')
              const gpsSpan = winDom.querySelector('.status-gps')
              if (devSpan) {
                let text, color
                if (item.devChannelOnline === 'online') {
                  text = '在线'
                  color = '#00ff66'
                } else if (item.devChannelOnline === 'unknown') {
                  text = '身份异常'
                  color = '#ffcc00'
                } else {
                  text = '离线'
                  color = '#ff2a2a'
                }
                devSpan.textContent = text
                devSpan.style.color = color
              }
              if (gpsSpan) {
                let text, color
                if (item.gpsChannelOnline === 'online') {
                  text = '在线'
                  color = '#00ff66'
                } else if (item.gpsChannelOnline === 'unknown') {
                  text = '身份异常'
                  color = '#ffcc00'
                } else {
                  text = '离线'
                  color = '#ff2a2a'
                }
                gpsSpan.textContent = text
                gpsSpan.style.color = color
              }
              const btn = winDom.querySelector('.device-panel-btn')
              if (btn) {
                btn.onclick = (e) => {
                  e.stopPropagation()
                  mainInfoWin.close()
                  if (!this.isDestroyed) this.openDevicePanel(row.catalogid)
                }
              }
            }, 150)
            this.infoWinOpenTimers.push(timerId)
          }

          mainInfoWin.on('open', item._handlers.open)

          this.dbGreenMarkers.push(item)
        })
      } catch (err) {
        console.error('读取数据库点位异常', err)
      }
    },

    addManualMarker (pointInfo) {
      const lng = parseFloat(pointInfo.lng)
      const lat = parseFloat(pointInfo.lat)

      const orangeDeviceIcon = new window.AMap.Icon({
        size: new window.AMap.Size(48, 64),
        image: 'data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iNDgiIGhlaWdodD0iNjQiIHZpZXdCb3g9IjAgMCA0OCA2NCIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KICA8cmVjdCB4PSIyIiB5PSIyIiB3aWR0aD0iNDQiIGhlaWdodD0iNjAiIHJ4PSI0IiBzdHJva2U9IiNmNzgwMDAiIHN0cm9rZS13aWR0aD0iMyIgZmlsbD0iIzIwMDgwMCIvPgogIDxyZWN0IHg9IjgiIHk9IjEwIiB3aWR0aD0iMzIiIGhlaWdodD0iMTIiIGZpbGw9IiNmNzgwMDAiLz4KICA8cGF0aCBkPSJNMjYgMzAgTDIyIDM4IEwyOCAzOCBMMjQgNDgiIHN0cm9rZT0iI2Y3ODAwMCIgc3Ryb2tlLXdpZHRoPSI1IiBmaWxsPSJub25lIiBzdHJva2UtbGluZWNhcD0icm91bmQiLz4KICA8cmVjdCB4PSItNiIgeT0iMTQiIHdpZHRoPSI4IiBoZWlnaHQ9IjE2IiByeD0iMiIgc3Ryb2tlPSIjZjc4MDAwIiBzdHJva2Utd2lkdGg9IjIiIGZpbGw9Im5vbmUiLz4KICA8cmVjdCB4PSItNiIgeT0iMzgiIHdpZHRoPSI4IiBoZWlnaHQ9IjE2IiByeD0iMiIgc3Ryb2tlPSIjZjc4MDAwIiBzdHJva2Utd2lkdGg9IjIiIGZpbGw9Im5vbmUiLz4KPC9zdmc+',
        imageSize: new window.AMap.Size(48, 64)
      })

      const marker = new window.AMap.Marker({ position: [lng, lat], icon: orangeDeviceIcon })
      const pointTextLabel = new window.AMap.Text({
        position: [lng, lat],
        text: pointInfo.name,
        offset: new window.AMap.Pixel(-3, -45),
        style: { color: '#ff7800', fontSize: '14px', fontWeight: 'bold', textShadow: '0 0 3px #000', whiteSpace: 'nowrap' }
      })

      const hoverInfoWin = new window.AMap.InfoWindow({
        content: `<div style="color:#fff;background:rgba(0,20,40,0.9);padding:8px 10px;border:1px solid #00ffff;border-radius:4px;font-size:13px;line-height:1.6;"><div>ID：${pointInfo.id}</div><div>名称：${pointInfo.name}</div><div>类型：${pointInfo.type || '未分类'}</div><div>归属：${pointInfo.belong}</div><div>GCJ经纬度：${lng},${lat}</div><div>WGS经纬度：${pointInfo.wgsLng},${pointInfo.wgsLat}</div></div>`,
        offset: new window.AMap.Pixel(0, -35)
      })

      const hoverOverHandler = () => { if (!this.isDestroyed) hoverInfoWin.open(this.map, marker.getPosition()) }
      const hoverOutHandler = () => { if (!this.isDestroyed) hoverInfoWin.close() }
      const clickHandler = () => {
        if (this.isDestroyed) return
        this.manualClickInfoWins.forEach(win => win.close())
        this.manualClickInfoWins = []
        const clickInfoWin = new window.AMap.InfoWindow({
          content: `<div style="color:#fff;background:rgba(0,20,40,0.9);padding:10px;border:1px solid #ff7800;border-radius:4px;font-size:13px;line-height:1.7;">归属：${pointInfo.belong}<br/>名称：${pointInfo.name}<br/>ID：${pointInfo.id}<br/>GCJ：${lng},${lat}<br/>WGS：${pointInfo.wgsLng},${pointInfo.wgsLat}</div>`,
          offset: new window.AMap.Pixel(0, -40),
          isCustom: true
        })
        clickInfoWin.open(this.map, marker.getPosition())
        this.manualClickInfoWins.push(clickInfoWin)
      }

      marker.on('mouseover', hoverOverHandler)
      marker.on('mouseout', hoverOutHandler)
      marker.on('click', clickHandler)

      this.map.add(marker)
      this.map.add(pointTextLabel)

      // 同样阻断 Vue 对 AMap 对象的观察
      const item = {
        _clickHandler: clickHandler,
        _hoverOverHandler: hoverOverHandler,
        _hoverOutHandler: hoverOutHandler
      }
      Object.defineProperty(item, 'marker', { value: marker, enumerable: false, writable: true, configurable: true })
      Object.defineProperty(item, 'label', { value: pointTextLabel, enumerable: false, writable: true, configurable: true })

      this.manualMarkers.push(item)
      this.manualPointList.push({ ...pointInfo, lng, lat })
      this.map.setZoomAndCenter(15, [lng, lat])
      console.log('✅ 点位添加成功', this.manualPointList, this.manualMarkers)
    },

    removePoint (index) {
      const item = this.manualMarkers[index]
      if (item.marker) {
        item.marker.off('mouseover')
        item.marker.off('mouseout')
        item.marker.off('click')
      }
      if (item.marker && this.map) this.map.remove(item.marker)
      if (item.label && this.map) this.map.remove(item.label)
      this.manualMarkers.splice(index, 1)
      this.manualPointList.splice(index, 1)
    },

    saveAllPoints () {
      console.log('待保存点位集合', this.manualPointList)
      this.showTip(`共${this.manualPointList.length}个点位，数据已打印控制台`)
      if (this.manualPointList.length > 0) {
        for (const point of this.manualPointList) {
          const singlePoint = {
            catalogid: point.id,
            parentid: '11',
            label: point.name,
            stationtype: 1,
            commtype: '',
            protocoltype: point.type,
            positioninfo: '',
            addinfo: '',
            ipaddress: '',
            ipport: '',
            childrennum: '',
            gpslng: point.wgsLng,
            gpslat: point.wgsLat,
            gcjlng: point.lng,
            gcjlat: point.lat
          }
          this.saveAllPointsToDB(singlePoint)
        }
      }
    },

    saveAllPointsToDB (e) {
      this.instance({ url: '/tree/addnode', method: 'post', data: e }).then(res => {
        if (res.data.code === 1) {
          console.log('数据库添加树节点成功', res.data.result)
          this.$message.success('添加树节点成功')
        } else {
          console.log('数据库添加树节点失败', res.data.result)
          this.$message.error('添加树节点失败')
        }
      })
    },

    locatePointByIndex (idx) {
      const point = this.manualPointList[idx]
      this.map.setZoomAndCenter(16, [parseFloat(point.lng), parseFloat(point.lat)])
    },

    locatePoint () {
      if (this.manualPointList.length === 0) return
      const firstPoint = this.manualPointList[0]
      this.map.setCenter([firstPoint.lng, firstPoint.lat])
      this.map.setZoom(14)
    },

    handleClickRow (deviceId) {
      const target = this.dbGreenMarkers.find(d => d.id === deviceId)
      if (!target) return this.showTip('未找到该点位')
      const lng = Number(target.gcjLng)
      const lat = Number(target.gcjLat)
      if (isNaN(lng) || isNaN(lat)) return this.showTip('坐标无效')
      this.map.setZoomAndCenter(16, [lng, lat])
    },

    locatePointByID (deviceId) {
      const target = this.dbGreenMarkers.find(d => d.id === deviceId)
      if (!target) return this.showTip('未找到该点位')
      const lng = Number(target.gcjLng)
      const lat = Number(target.gcjLat)
      if (isNaN(lng) || isNaN(lat)) return this.showTip('坐标无效')
      this.map.setZoomAndCenter(16, [lng, lat])
      this.remoteId = deviceId
    },

    gcj02ToWgs84 (gcjLon, gcjLat) {
      const PI = 3.1415926535897932384626
      const a = 6378245.0
      const ee = 0.00669342162296594323
      const outOfChina = (lon, lat) => lon < 72.004 || lon > 137.8347 || lat < 0.8293 || lat > 55.8271
      if (outOfChina(gcjLon, gcjLat)) return [gcjLon, gcjLat]
      const transformLat = (x, y) => {
        let ret = -100.0 + 2.0 * x + 3.0 * y + 0.2 * y * y + 0.1 * x * y + 0.2 * Math.sqrt(Math.abs(x))
        ret += (20.0 * Math.sin(6.0 * x * PI) + 20.0 * Math.sin(2.0 * x * PI)) * 2.0 / 3.0
        ret += (20.0 * Math.sin(y * PI) + 40.0 * Math.sin(y / 3.0 * PI)) * 2.0 / 3.0
        ret += (160.0 * Math.sin(y / 12.0 * PI) + 320.0 * Math.sin(y * PI / 30.0)) * 2.0 / 3.0
        return ret
      }
      const transformLon = (x, y) => {
        let ret = 300.0 + x + 2.0 * y + 0.1 * x * x + 0.1 * x * y + 0.1 * Math.sqrt(Math.abs(x))
        ret += (20.0 * Math.sin(6.0 * x * PI) + 20.0 * Math.sin(2.0 * x * PI)) * 2.0 / 3.0
        ret += (20.0 * Math.sin(x * PI) + 40.0 * Math.sin(x / 3.0 * PI)) * 2.0 / 3.0
        ret += (150.0 * Math.sin(x / 12.0 * PI) + 300.0 * Math.sin(x / 30.0)) * 2.0 / 3.0
        return ret
      }
      let dLat = transformLat(gcjLon - 105.0, gcjLat - 35.0)
      let dLon = transformLon(gcjLon - 105.0, gcjLat - 35.0)
      const radLat = gcjLat / 180.0 * PI
      const magic = Math.sin(radLat)
      const magic2 = 1 - ee * magic * magic
      const sqrtMagic = Math.sqrt(magic2)
      dLat = (dLat * 180.0) / ((a * (1 - ee)) / (magic2 * sqrtMagic) * PI)
      dLon = (dLon * 180.0) / (a / sqrtMagic * Math.cos(radLat) * PI)
      return [gcjLon - dLon, gcjLat - dLat]
    },

    goDefaultCenter () {
      this.map.setZoomAndCenter(12, [this.defaultLng, this.defaultLat])
      this.createCenterMarker(this.defaultLng, this.defaultLat, '地图中心')
    },

    createCenterMarker (lng, lat, name) {
      this.destroyCenterMarker()
      const pos = new window.AMap.LngLat(lng, lat)
      const dropIcon = new window.AMap.Icon({
        size: new window.AMap.Size(44, 48),
        image: 'data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHdpZHRoPSI0NCIgaGVpZ2h0PSI0OCIgdmlld0JveD0iMCAwIDQ0IDQ4Ij48cGF0aCBkPSJNMjIgMiBDMzIgMTIgNDAgMjcgMjIgNDYgNCAyNyAxMiAxMiAyMiAyWiIgZmlsbD0iIzAwNzZmZiIvPjxjaXJjbGUgY3g9IjIyIiBjeT0iMjgiIHI9IjYiIGZpbGw9IndoaXRlIi8+PC9zdmc+',
        imageSize: new window.AMap.Size(44, 48)
      })
      this.centerMarker = new window.AMap.Marker({ position: pos, icon: dropIcon, zIndex: 999, title: '地图中心点' })
      this.centerLabel = null
      this.map.add(this.centerMarker)
    },

    destroyCenterMarker () {
      if (this.centerMarker && this.map) { this.map.remove(this.centerMarker); this.centerMarker = null }
      if (this.centerLabel && this.map) { this.map.remove(this.centerLabel); this.centerLabel = null }
    },

    updateMapPointByID (data) {
      if (!data || !data.cid) return
      const targetIndex = this.dbGreenMarkers.findIndex(item => (item.id || '').trim() === (data.cid || '').trim())
      if (targetIndex === -1) { console.warn('未匹配到该点位ID：', data.cid); return }
      // 未匹配设备，另行处理，未实现
      const currPoint = this.dbGreenMarkers[targetIndex]
      if (!currPoint.marker || !currPoint.marker.getMap()) { console.warn('Marker脱离地图，无法更新'); return }
      // currPoint.marker.setIcon(currPoint.greenIcon)
      currPoint.marker.setPosition([data.gcjLng, data.gcjLat])
      if (currPoint.label) currPoint.label.setPosition([data.gcjLng, data.gcjLat])
      // currPoint.online = true 20261020 cancel
      currPoint.gcjLng = data.gcjLng
      currPoint.gcjLat = data.gcjLat
      currPoint.sn = data.sn
      // console.log('✅ [updateMapPointByID]：地图绿点+表格在线文字不刷新，只改经纬度✅')
    },

    locateCenterMarker () {
      if (!this.centerMarker) { this.showTip('暂无实时定位标记'); return }
      const pos = this.centerMarker.getPosition()
      this.map.setZoomAndCenter(16, [pos.lng, pos.lat])
    },

    onSearchFocus () {
      this.showDropdown = true
      if (this.searchKey.trim()) this.handleSearch()
    },

    handleSearch () {
      const keyword = this.searchKey.trim().toLowerCase()
      this.matchDeviceList = []
      this.matchPoiList = []
      this.totalResult = []
      clearTimeout(this.dropdownTimer)
      this.dropdownTimer = null
      this.showDropdown = true
      if (!keyword) { this.showDropdown = false; return }
      this.matchDeviceList = this.dbGreenMarkers.filter(item => {
        const name = String(item.name || '').toLowerCase()
        const id = String(item.id).toLowerCase()
        return name.includes(keyword) || id.includes(keyword)
      })
      if (this.matchDeviceList.length === 0 && this.placeSearch) {
        this.placeSearch.search(keyword, (status, res) => {
          if (this.isDestroyed) return
          if (status === 'complete' && res.poiList.pois.length) this.matchPoiList = res.poiList.pois
          this.totalResult = [...this.matchDeviceList, ...this.matchPoiList]
        })
      } else {
        this.totalResult = [...this.matchDeviceList, ...this.matchPoiList]
      }
    },

    closeSearchDropdown (e) {
      const searchDom = document.querySelector('.map-search-wrap')
      if (searchDom && searchDom.contains(e.target)) return
      this.showDropdown = false
    },

    selectDeviceItem (device) {
      this.searchKey = device.name || device.id
      this.showDropdown = false
      this.$nextTick(() => { this.handleSearch(); this.handleClickRow(device.id) })
    },

    selectPoiItem (poi) {
      this.searchKey = poi.name
      this.showDropdown = false
      const [lng, lat] = poi.location.split(',')
      this.map.setZoomAndCenter(15, [Number(lng), Number(lat)])
    },

    hideDropdownTimer () {
      this.dropdownTimer = setTimeout(() => { this.showDropdown = false }, 220)
    },

    getHeightsWidths () {
      var contentHeight = $(window).height() - 110
      var menuHeight = $('.menubanner').outerHeight()
      $('.content').height(contentHeight)
      $('.orgTreeList').css('top', menuHeight)
      if ($('.orgTreeList').hasClass('treeListShow')) {
        var contentWidth = $(window).width()
        var treeWidth = $('.orgTreeList').width()
        $('.content').css('left', 0)
        $('.content').width(contentWidth - treeWidth)
        $('.screen-page').width(contentWidth - treeWidth)
      } else {
        var contentWidths = $(window).width()
        $('.content').css('left', 0)
        $('.content').width(contentWidths)
        $('.screen-page').width(contentWidths)
      }
      // this.$nextTick(() => {
      //   if (this.$refs.chartLine) {
      //     const chart = echarts.getInstanceByDom(this.$refs.chartLine)
      //     if (chart) chart.resize()
      //   }
      // })
      this.$nextTick(() => {
        if (this.chartInstance && !this.chartInstance.isDisposed()) {
          this.chartInstance.resize()
        }
      })
    },

    updateTime () {
      const date = new Date()
      const week = ['周日', '周一', '周二', '周三', '周四', '周五', '周六']
      const w = week[date.getDay()]
      const y = date.getFullYear()
      const m = (date.getMonth() + 1).toString().padStart(2, '0')
      const d = date.getDate().toString().padStart(2, '0')
      const hh = date.getHours().toString().padStart(2, '0')
      const mm = date.getMinutes().toString().padStart(2, '0')
      const ss = date.getSeconds().toString().padStart(2, '0')
      this.nowTime = `${w} ${y}-${m}-${d} ${hh}:${mm}:${ss}`
    },

    // initLineChart () {
    //   if (!this.$refs.chartLine) return
    //   if (this.chartInstance) { this.chartInstance.dispose(); this.chartInstance = null }
    //   this.chartInstance = echarts.init(this.$refs.chartLine)
    //   this.chartInstance.setOption({
    //     backgroundColor: 'transparent',
    //     tooltip: { trigger: 'axis' },
    //     grid: { left: 25, right: 25, top: 15, bottom: 45, containLabel: true },
    //     xAxis: { type: 'category', data: Array.from({ length: 20 }, (i) => (i + 1).toString()) },
    //     yAxis: { type: 'value', min: 0, max: 3 },
    //     series: [{ name: '电耗', type: 'line', smooth: true, data: [2.5, 2.5, 2.5, 2.5, 2.4, 2.2, 2.0, 1.8, 1.5, 1.2, 1.0, 0.8, 0.6, 0.5, 0.4, 0.3, 0.2, 0.2] }]
    //   })
    // }
    initLineChart () {
      // 安全销毁旧实例，防止重复 init 导致内存泄漏
      this.safeDisposeChart()
      if (!this.$refs.chartLine) return

      this.chartInstance = echarts.init(this.$refs.chartLine)

      const option = {
        backgroundColor: 'transparent',
        tooltip: { trigger: 'axis' },
        grid: { left: 25, right: 25, top: 15, bottom: 45, containLabel: true },
        xAxis: {
          type: 'category',
          data: Array.from({ length: 20 }, (_, i) => (i + 1).toString()),
          axisLine: { lineStyle: { color: '#00ffff' } },
          axisLabel: { color: '#fff' }
        },
        yAxis: {
          type: 'value',
          min: 0,
          max: 3,
          axisLine: { lineStyle: { color: '#00ffff' } },
          axisLabel: { color: '#fff' },
          splitLine: { lineStyle: { color: 'rgba(0,255,255,0.1)' } }
        },
        series: [{
          name: '电耗',
          type: 'line',
          smooth: true,
          data: [2.5, 2.5, 2.5, 2.5, 2.4, 2.2, 2.0, 1.8, 1.5, 1.2, 1.0, 0.8, 0.6, 0.5, 0.4, 0.3, 0.2, 0.2],
          lineStyle: { color: '#00ffff', width: 2 },
          areaStyle: {
            color: new echarts.graphic.LinearGradient(0, 0, 0, 1, [
              { offset: 0, color: 'rgba(0,255,255,0.4)' },
              { offset: 1, color: 'rgba(0,255,255,0.05)' }
            ])
          },
          itemStyle: { color: '#00ffff' }
        }]
      }

      this.chartInstance.setOption(option)

      // 绑定 resize 事件（只绑定一次，避免重复监听导致内存泄漏）
      if (!this._chartResizeHandler) {
        this._chartResizeHandler = () => {
          if (this.chartInstance && !this.chartInstance.isDisposed()) {
            this.chartInstance.resize()
          }
        }
        window.addEventListener('resize', this._chartResizeHandler)
      }
    }
  }
}
</script>

<style scoped>
.screen-page {
  height: 100%;
  background: #0b1229 !important;
  color: #fff;
  overflow: visible !important;
  overflow-x: hidden !important;
  display: flex !important;
  flex-direction: column;
  box-sizing: border-box !important;
  width: 100%;
}

.top-bar {
  width: 100%;
  height: 40px;
  background: linear-gradient(to right, #031c3e, #062a5c);
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 20px;
  border-bottom: 1px solid #00ffff;
  flex-shrink: 0;
  box-sizing: border-box !important;
  position: relative;
}

.top-left {
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 16px;
}
.user-label,
.tenant-label {
  color: #78c8e8;
}
.user-val,
.tenant-val {
  color: #fff;
  font-weight: bold;
}

.top-right {
  display: flex;
  align-items: center;
  gap: 10px;
}

.select {
  background: #0b2a5a;
  color: #fff;
  border: 1px solid #00ffff;
  padding: 4px 8px;
}

.btn {
  background: #00ffff;
  color: #000;
  border: none;
  padding: 4px 10px;
  cursor: pointer;
}

.top-title {
  width: auto;
  text-align: unset;
  margin: 0;
  padding: 0;
  position: absolute;
  left: 50%;
  top: 50%;
  transform: translate(-50%, -50%);
  white-space: nowrap;
  font-size: 26px;
  font-weight: 600;
  color: #00ffff;
  letter-spacing: 1.5px;
  z-index: 2;
}

.time {
  color: #00ffff;
  margin-left: 10px;
  font-size: 14px;
}

.content-screen {
  flex: 1 !important;
  display: flex !important;
  flex-wrap: nowrap !important;
  padding: 1px;
  gap: 14px;
  min-height: unset !important;
  height: auto !important;
  box-sizing: border-box;
  width: 100% !important;
}

.left-box {
  width: 18%;
  min-width: 220px;
  display: flex;
  flex-direction: column;
  gap: 15px;
}

.center-box {
  flex: 1;
  min-width: 0;
}

.right-box {
  width: 19%;
  min-width: 240px;
  flex-shrink: 0;
  display: flex;
  flex-direction: column;
  overflow: hidden; /* 关键，阻止子元素向外撑 */
}

/* 恢复你原来 panel，不要改它为 flex */
.panel {
  width: 100%;
  padding: 0;
  box-sizing: border-box;
  position: relative;
  background-color: #0b1229 !important;
  flex: 1;
}

/* 标题 + tab 正常流，然后滚动容器限制高度 */
.scroll-wrap {
  /* 估算：减去标题、tab、搜索框高度，按需微调 */
  max-height: calc(100% - 120px);
  /*max-height: 300px;*/
  overflow-y: auto;
  min-height: 0;
}

/* 可选滚动条美化 */
.scroll-wrap::-webkit-scrollbar {
  width: 8px;
}
.scroll-wrap::-webkit-scrollbar-track {
  background: rgba(0, 22, 45, 0.45);
  border-radius: 4px;
}
.scroll-wrap::-webkit-scrollbar-thumb {
  background: #00ffff;
  border-radius: 4px;
  box-shadow: 0 0 7px rgba(0, 255, 255, 0.55);
}
.scroll-wrap::-webkit-scrollbar-thumb:hover {
  background: #70ffff;
  box-shadow: 0 0 12px rgba(0, 255, 255, 0.85);
}

.m-top {
  margin-top: 15px;
}

.panel-title {
  text-align: center;
  color: #00ffff;
  font-size: 26px;
  margin-bottom: 15px;
}

.stat-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px 12px;
  padding: 8px 12px;
}

.stat-card {
  text-align: center;
}

.stat-card .num {
  font-size: 36px;
  color: #00ffff;
  font-weight: bold;
  line-height: 1;
  text-shadow: 0 0 8px rgba(0,255,255,0.6);
  font-family: "DS-Digital", "LED Digital", monospace;
}

.stat-card .unit {
  font-size: 20px;
  color: #00ffff;
  margin: 4px 0;
}

.stat-card .label {
  font-size: 22px;
  color: #fff;
  opacity: 0.9;
}

.date-box {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 8px;
  color: #fff;
  padding: 0 12px;
}

.input-month {
  background: #0b2a5a;
  color: #fff;
  border: 1px solid #00ffff;
  padding: 4px 8px;
  font-size: 16px;
}

.chart-title {
  color: #ff9500;
  font-size: 18px;
  margin-bottom: 8px;
  padding: 0 12px;
}

.chart {
  width: 100%;
  box-sizing: border-box;
  padding: 0 8px;
  min-height: 200px;
}

.map-panel {
  padding: 0 !important;
  height: 100% !important;
}

.map-box {
  width: calc(100% - 20px) !important;
  height: calc(100% - 10px) !important;
  background: #08254a;
  border: 1px solid #00ffff;
  position: relative;
  overflow: hidden;
  margin: 5px auto !important;
}

.search-input {
  width: calc(100% - 20px);
  margin: 4px 10px 12px 10px;
  background: #0b2a5a;
  color: #fff;
  border: 1px solid #00ffff;
  padding: 6px;
  box-sizing: border-box;
}
/* tab */
 .tab-bar {
  display: flex;
  justify-content: flex-start;
  gap: 8px;
  padding: 0 10px 8px 10px;
}
.tab-item {
  padding: 5px 14px;
  font-size: 13px;
  color: #8ab8d8;
  cursor: pointer;
  border-radius: 3px;
  border: 1px solid rgba(0, 255, 255, 0.35);
  transition: all 0.2s ease;
  &.active {
    color: #00ffff;
    border-color: #00ffff;
    background: rgba(0, 255, 255, 0.1);
  }
  &:hover {
    color: #00ffff;
    border-color: rgba(0, 255, 255, 0.6);
  }
}
/* tab end */
/*device-table*/
.device-table {
  width: calc(100% - 20px);
  margin: 0 10px;
  border-collapse: collapse;
  font-size: 14px;
}

.device-table th,
.device-table td {
  border: 1px solid #00ffff;
  padding: 8px;
  text-align: center;
}

.device-table th {
  background: #023a70;
  color: #00ffff;
}
/* 第3列：4G序列号，长数字自动换行 */
.device-table td:nth-child(3) {
  word-break: break-all;
}

.offline {
  color: #ff2a2a;
  font-weight: bold;
}

.online {
  color: #00ff66;
  font-weight: bold;
}
.unknown {
  color: #ffcc00;
  font-weight: bold;
}
/*device-table end*/
.screen-full {
  position: fixed !important;
  top: 0 !important;
  left: 0 !important;
  width: 100vw !important;
  height: 100vh !important;
  z-index: 999 !important;
  overflow: hidden !important;
}

.screen-full .content-screen {
  height: calc(100% - 60px) !important;
  padding-bottom: 15px !important;
}
/* 大屏模式隐藏外层底部 bottomTools */
/deep/ body:has(.screen-full) .bottomTools {
  display: none !important;
}
/* screen full */
/*screen full end */

.map-tool-bar {
  position: absolute;
  top: 10px !important;
  left: 10px;
  z-index: 999;
  display: flex;
  gap: 8px;
}

.tool-btn {
  background: #0a78ff;
  color: #fff;
  border: none;
  padding: 5px 10px;
  border-radius: 3px;
}

.tool-btn.active {
  background: #ff7800;
}

.clear-btn {
  background: #666;
}

.save-btn {
  background: #00c48c;
}

.map-point-list {
  position: absolute;
  top: 60px;
  left: 10px;
  background: rgba(0,0,0,0.75);
  padding: 10px;
  border: 1px solid #ff7800;
  border-radius: 4px;
  z-index: 998;
  min-width: 220px;
}

.list-title {
  color: #ff7800;
  font-weight: bold;
  margin-bottom: 8px;
}

.point-item {
  display: flex;
  justify-content: space-between;
  color: #fff;
  font-size: 12px;
  padding: 3px 0;
}

.point-item button {
  background: #f33;
  border: none;
  color: #fff;
  font-size: 10px;
  padding: 1px 4px;
}

.point-mask {
  position: fixed;
  left: 0;
  top: 0;
  width: 100vw;
  height: 100vh;
  background: rgba(0, 0, 0, 0.7);
  z-index: 9999;
  display: flex;
  align-items: center;
  justify-content: center;
}

.point-dialog {
  width: 440px;
  background: #0b1229;
  border: 1px solid #00ffff;
  padding: 24px;
  border-radius: 6px;
}

.dialog-header {
  font-size: 20px;
  color: #00ffff;
  text-align: center;
  margin-bottom: 20px;
}

.form-row {
  display: flex;
  align-items: center;
  margin-bottom: 16px;
}

.form-row label {
  width: 95px;
  color: #fff;
}

.form-row input {
  flex: 1;
  height: 36px;
  background: #0b2a5a;
  border: 1px solid #00ffff;
  color: #fff;
  padding: 0 10px;
}

.dialog-btns {
  display: flex;
  justify-content: flex-end;
  gap: 12px;
  margin-top: 24px;
}

.btn-cancel {
  padding: 6px 16px;
  background: #555;
  border: none;
  color: #fff;
}

.btn-confirm {
  padding: 6px 16px;
  background: #00c48c;
  border: none;
  color: #000;
}

.point-type-select {
  flex: 1;
  height: 36px;
  background: #0b2a5a;
  border: 1px solid #00ffff;
  color: #fff;
  padding: 0 10px;
  font-size: 16px;
  box-sizing: border-box;
  appearance: none;
  -webkit-appearance: none;
  background-image: url("data:image/svg+xml;utf8,<svg fill='cyan' height='20' viewBox='0 0 24 24' width='20' xmlns='http://www.w3.org/2000/svg'><path d='M7 10l5 5 5-5z'/></svg>");
  background-repeat: no-repeat;
  background-position: right 10px center;
  padding-right: 30px;
}

.map-top-btn {
  height: 36px;
  width: 100px;
  padding: 0 12px;
  border: none;
  border-radius: 3px;
  background-color: #0a78ff;
  color: #ffffff;
  font-size: 14px;
  cursor: pointer;
  box-shadow: 0 2px 6px rgba(0,0,0,0.45);
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 4px;
  white-space: nowrap;
}

.map-top-btn:hover {
  background-color: #0767dd;
}

.tip-mask {
  position: fixed;
  top: 0;
  left: 0;
  width: 100vw;
  height: 100vh;
  background: rgba(0,0,0,0.5);
  z-index: 999999;
  display: flex;
  align-items: center;
  justify-content: center;
}

.tip-box {
  background: #0b1229;
  border: 1px solid #00ffff;
  padding: 20px 26px;
  border-radius: 6px;
  color: #fff;
  text-align: center;
}

.tip-box p {
  margin: 0 0 16px;
  line-height: 1.7;
}

.tip-btn {
  padding: 5px 18px;
  background: #0a78ff;
  color: #fff;
  border: none;
  border-radius: 3px;
  cursor: pointer;
}

.map-search-wrap {
  position: absolute;
  top: 16px;
  left: 50%;
  transform: translateX(-50%);
  width: 300px;
  z-index: 1005;
}

/deep/ .map-search-wrap .el-input__inner {
  height: 36px;
  line-height: 36px;
  background-color: #0a78ff;
  border: none;
  border-radius: 3px;
  color: #ffffff;
  font-size: 14px;
  padding-left: 42px;
  padding-right: 16px;
  box-shadow: 0 2px 6px rgba(0,0,0,0.45);
  transition: background-color 0.2s ease;
}

/deep/ .map-search-wrap .el-input__prefix {
  color: #fff;
  left: 14px;
}

/deep/ .map-search-wrap .el-input__inner::placeholder {
  color: rgba(255, 255, 255, 0.72);
}

/deep/ .map-search-wrap .el-input__inner:hover {
  background-color: #0767dd;
}

/deep/ .map-search-wrap .el-input__inner:focus {
  background-color: #065bc9;
  box-shadow: 0 0 0 2px rgba(10, 120, 255, 0.35), 0 2px 6px rgba(0,0,0,0.45);
}

/deep/ .map-search-wrap .el-input__inner:focus-visible {
  outline: none;
}

/deep/ .map-search-wrap .el-input__clear {
  color: rgba(255,255,255,0.8);
}

/deep/ .amap-toolbar {
  top: 40px !important;
  left: 16px !important;
}

.search-dropdown-panel {
  width: 100%; /* 加上这一行，下拉和输入框同宽 */
  margin-top: 6px;
  background: rgba(11, 18, 41, 0.96);
  border: 1px solid #00ffff;
  border-radius: 8px;
  max-height: 340px;
  overflow-y: auto;
}

.dropdown-group-title {
  padding: 8px 16px;
  font-size: 12px;
  color: #00ffff;
  background: rgba(0, 60, 120, 0.3);
}

.dropdown-item {
  padding: 10px 16px;
  cursor: pointer;
  transition: background 0.2s;
}

.dropdown-item:hover {
  background: rgba(0, 255, 255, 0.15);
}

.item-name {
  font-size: 14px;
  color: #ffffff;
}

.item-desc {
  font-size: 12px;
  color: #99ccdd;
  margin-top: 3px;
}

.device-item .item-name {
  color: #00ff66;
}

.poi-item .item-name {
  color: #00ffff;
}
.map-wrapper {
  position: relative;
  width: 100%;
  height: 100%;
}

/* UI 覆盖层：与 .map-box 完全重合，不会被高德清空 */
.map-ui-overlay {
  position: absolute;
  top: 5px;
  left: 10px;
  right: 10px;
  bottom: 5px;
  pointer-events: none;   /* 点击穿透到下方地图 */
  z-index: 1000;
}

/* 恢复 overlay 内所有元素的点击交互 */
.map-ui-overlay > * {
  pointer-events: auto;
}
::v-deep .device-panel-tip {
  background: rgba(8, 18, 36, 0.95) !important;
  border: 1px solid #3998ff !important;
  color: #ffffff !important;
  font-size: 12px !important;
  padding: 5px 9px !important;
  border-radius: 4px !important;
  box-shadow: 0 2px 10px rgba(0,0,0,0.4) !important;
}
::v-deep .device-panel-tip .popper__arrow::after {
  border-top-color: rgba(8, 18, 36, 0.95) !important;
}
/* 搜索框文字清晰化 */
::v-deep .map-search-wrap .el-input__inner {
  color: #ffffff !important;
  font-size: 14px !important;
  font-weight: 500 !important;
  letter-spacing: 0.5px;
  text-shadow: 0 0 4px rgba(0, 255, 255, 0.35);
}

/* placeholder 也稍微清晰一点 */
::v-deep .map-search-wrap .el-input__inner::placeholder {
  color: #9cb6d4 !important;
  font-size: 13px !important;
  letter-spacing: 0.5px;
}

</style>
<style>
body.is-screen-full .bottomTools {
  display: none !important;
}
.map-search-wrap .el-input__inner {
  color: #ffffff !important;
  font-size: 14px !important;
  font-weight: 500 !important;
}
.map-search-wrap .el-input__inner::placeholder {
  color: #a0c2e8 !important;
  font-size: 13px !important;
}
</style>
