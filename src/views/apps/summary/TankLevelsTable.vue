<template>
  <div class="w-full p-2">
    <div class="max-w-7xl mx-auto">
      
      <h2 class="text-center m-0 p-0 leading-none text-xl text-gray-800 font-bold">
        {{ currentTime }}
      </h2>

      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4 place-items-center mt-0 pt-0">
        
        <div
          v-for="row in rows"
          :key="row.deviceKey"
          class="flex justify-center w-full"
        >
          <div
            class="bg-white rounded-lg border-2 device-card p-2 cursor-pointer flex flex-col justify-between transition-all duration-200"
            @click="openChart(row.deviceKey)"
          >
            <div class="pb-1 mb-0 border-b-0">
              <h3 class="text-center text-lg font-bold text-gray-900 leading-tight px-1">
                {{ row.location }}
              </h3>
            </div>

            <div class="flex flex-row items-center justify-between mb-1 flex-grow">
              
              <div class="w-1/2 flex justify-start">
                <img
                  :id="`tank-icon-${row.deviceKey}`"
                  class="tank-icon"
                  :class="row.deviceKey"
                  :src="require('@/assets/images/diagrams/pond-icon.png')"
                  @loaded="svgMounted($event)"
                />
              </div>

              <div class="w-1/2 flex flex-col justify-center items-center pl-1">
                <span class="text-black font-medium font-bold mb-0">
                  Fill Percentage
                </span>
                
                <span class="text-xl font-bold text-black leading-none mt-1">
                  {{ row.fillPercentage }}
                </span>
              </div>
            </div>

            <div class="flex flex-row justify-between items-start mt-0 pt-1">
              
              <div class="flex flex-col justify-start items-start">
                <img
                  class="w-6 mb-0"
                  :src="appIcons['battery-' + row.batteryStatus]"
                  alt="Battery Status"
                />
                <p class="mb-0 text-sm font-bold text-gray-700 leading-none mt-0">
                  {{ row.battery }} <span v-if="row.battery" class="text-xxs font-normal text-gray-500"></span>
                  <span v-else>-</span>
                </p>
              </div>

              <div class="flex flex-col justify-end items-center">
                <img
                  class="w-6 mb-0"
                  :src="appIcons['wifi-' + row.communicationStatus]"
                  alt="Connection Status"
                />
                <p class="mb-0 text-sm text-black font-bold whitespace-no-wrap leading-none mt-0">
                  {{ row.time }}
                </p>
              </div>

            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import appIcons from "@/@leecom/app-icons";
import InlineSvg from "vue-inline-svg";
import tankData from "@/data/tanks.json"; 

export default {
  components: {
    InlineSvg,
  },
  data() {
    return {
      rows: [],
      MODULE_NAME: "summaryModule",
      appIcons,
      currentTime: "Loading...",
    };
  },
  methods: {
    fetchTableData() {
      this.rows = tankData;
    },

    updateTime() {
      this.currentTime = this.$moment().format("HH:mm:ss DD MMMM YYYY");
    },
    openChart(deviceKey) {
      this.$router.push({
        name: "tanks",
        query: { deviceKey },
      });
    },
    svgMounted(event) {
    },
  },
  created() {
    this.fetchTableData();
    this.updateTime();

    setInterval(() => {
      this.updateTime();
    }, 1000);
  },
};
</script>

<style scoped>
@media (min-width: 767px) {
  .md\:block {
    display: block !important;
    visibility: visible;
  }
}

.device-card {
  border-color: #000000; 
  border-width: 2px;
  
  max-width: 280px;  
  min-height: 150px; 
  width: 100%;       
  
  background-color: #ffffff;
}

.device-card:hover {
  border-color: #333333;
}

.tank-icon {
  max-height: 60px;
  width: auto;
  display: block;
}

.text-xxs {
  font-size: 0.60rem;
}
</style>