<template>
  <Card dis-hover>
    <Steps :current="current" style="margin-bottom: 16px;">
      <Step :title="$t('createTboard.selDev')"></Step>
      <Step :title="$t('createTboard.selJob')"></Step>
      <Step :title="$t('createTboard.write')"></Step>
    </Steps>
    <div v-if="current===0">
      <comp-device-list ref="selectDevice" :prop-add-mode="false" :prop-multi-select="true" :prop-device-status="true"
                        :propCabinetType="propCabinetType"
                        @on-row-click="onSelectDeviceModalRowClick"
                        @get-selection="getDeviceSelection"></comp-device-list>
      <Row type="flex" justify="center" style="margin-top: 16px;">
        <Col>
          <Button style="margin-right: 32px; minWidth: 90px;" @click="onBackClick">{{ $t('public.btn_back') }}</Button>
          <!--<Button style="margin-right: 32px; width: 90px;" @click="showSelectDeviceModal=true">选择设备-->
          <!--</Button>-->
          <Button type="primary" style="minWidth: 90px;" @click="toPageChooseJob" :disabled="disableFlag">
            {{ $t('public.btn_next') }}( {{ selectedDevice.length }} )
          </Button>
        </Col>
      </Row>
    </div>

    <div v-if="current===1">
      <RadioGroup v-model="groupType" type="button" style="margin-bottom: 12px;">
        <Radio :label="1">{{ $t('functionalTest.list_1') }}</Radio>
        <Radio :label="2">{{ $t('functionalTest.list_2') }}</Radio>
        <Radio :label="3">{{ $t('functionalTest.list_3') }}</Radio>
      </RadioGroup>
      <div v-show="groupType===1">
        <Row>
          <comp-filter @on-return-data="onDefaultJobList" ref="jobFilter" :prop-default-device="selectedDevice"
                       @on-change="onJobFilterChange"></comp-filter>
        </Row>
        <Row type="flex">
          <Col span="14">
            <comp-job-list ref="jobList" :prop-multi-select="true" @on-row-click="JobOnRowClick"
                           :prop-show-job-type="true" :prop-accept-param="true"></comp-job-list>
          </Col>
          <Col span="2">
            <Row type="flex" justify="center" style="margin-top: 48px;">
              <Button @click="selectJob">
                {{ $t('public.btn_add') }}
                <Icon type="ios-arrow-forward"/>
              </Button>
            </Row>
          </Col>
          <Col span="8">
            <comp-job-list style="margin-top: 48px" ref="jobSelectedList" :prop-auto-load="false"
                           :prop-show-search="false"
                           :prop-show-counter="true" :prop-deletable="true" :prop-show-page="false"></comp-job-list>
            <Row type="flex" justify="center" style="margin-top: 32px;">
              <Button type="primary" style="minWidth: 90px;" @click="backToPageChooseDevice">
                {{ $t('public.btn_prev') }}
              </Button>
              <Button type="primary" style="minWidth: 90px; margin-left:32px;" @click="toPageFillInfo">
                {{ $t('public.btn_next') }}( {{ selectedJob.length }} )
              </Button>
            </Row>
          </Col>
        </Row>
      </div>
      <div v-show="groupType===2">
        <comp-test-set-select-view @on-back="backToPageChooseDevice"
                                   @on-next-step="toPageFillInfoNext"></comp-test-set-select-view>
      </div>
      <div v-show="groupType===3">
        <comp-creat-functional-test-excel-import @on-back="backToPageChooseDevice" :device="selectedDevice" :optioner="userId">
        </comp-creat-functional-test-excel-import>

      </div>

    </div>

    <div v-if="current===2">
      <Card :title="$t('functionalTest.cardTit')" dis-hover>
        <Form :label-width="120">
          <FormItem>
            <b slot="label">{{ $t('functionalTest.tboardName') }}</b>
            <Input v-model="tboardName" style="max-width: 1150px;" :maxlength="80"></Input>
          </FormItem>
          <FormItem>
            <b slot="label">{{ $t('functionalTest.isInputParamsForJob') }}</b>
            <input type="radio" v-model="isInputJobParams" :value="false"
                   @change="isInputJobParams = false"/>{{ $t('functionalTest.no') }}
            <input type="radio" style="margin: 0 10px 0 20px" v-model="isInputJobParams" :value="true"
                   @change="isInputJobParams = true"/>{{ $t('functionalTest.yes') }}
          </FormItem>
          <FormItem v-if="isInputJobParams===false">
            <b slot="label">{{ $t('functionalTest.tboardRepeatTime') }}</b>
            <InputNumber v-model="tboardRepeatTime" :min="1" :precision="0"></InputNumber>
            <span style="margin: 0 10px 0 20px">{{ $t('functionalTest.random') }}</span>
            <i-switch v-model="isRandom"/>
          </FormItem>
          <FormItem v-if="isInputJobParams===true">
            <b slot="label">{{ $t('functionalTest.inputParams') }}</b>
<!--            <el-input type="textarea" v-model="jobParams" :autosize="{ minRows: 2, maxRows: 6 }" placeholder="请输入内容"/>-->
            <textarea v-model="jobParams" ref="textarea" class="custom-textarea" @input="autoResize" placeholder='eg:{"0":["微信","我的"],"1":["钉钉","通讯录"]}'></textarea>
          </FormItem>
          <FormItem>
            <b slot="label">{{ $t('functionalTest.config') }}</b>
            <span> {{ $t('functionalTest.config_1') }} {{ selectedDevice.length }} {{ $t('functionalTest.config_4') }} {{ selectedJob.length }} {{ $t('functionalTest.config_5') }} </span>
          </FormItem>
          <FormItem>
            <b slot="label">{{ $t('functionalTest.selDev') }}</b>
            <ButtonGroup>
              <Button v-for="device in selectedDevice"
                      @click="showDeviceDetail=true;$refs.deviceDetail.refresh(device.id)">
                {{ device.device_name }}
              </Button>
            </ButtonGroup>
          </FormItem>
          <!--<FormItem>-->
          <!--<b slot="label">已选用例</b>-->
          <!---->
          <!--</FormItem>-->
        </Form>
      </Card>
      <Row type="flex" justify="center" style="margin-top: 32px;">
        <Button type="primary" style="minWidth: 80px;" @click="backToPageChooseJob">{{ $t('public.btn_prev') }}</Button>
        <Button type="primary" style="minWidth: 80px; margin-left:32px;" @click="complete(false)">
          {{ $t('functionalTest.complete') }}
        </Button>
      </Row>
    </div>

    <div v-if="current===3">
      <Card :title="$t('functionalTest.cardTit')" dis-hover>
        <Form :label-width="120">
          <FormItem>
            <b slot="label">{{ $t('functionalTest.tboardName') }}</b>
            <Input v-model="tboardName" style="max-width: 1150px;" :maxlength="80"></Input>
          </FormItem>
          <FormItem>
            <b slot="label">{{ $t('functionalTest.tboardRepeatTime') }}</b>
            <InputNumber v-model="tboardRepeatTime" :min="1" :precision="0"></InputNumber>
            <span style="margin: 0 10px 0 20px">{{ $t('functionalTest.random') }}</span>
            <i-switch v-model="isRandom"/>
          </FormItem>
          <FormItem>
            <b slot="label">{{ $t('functionalTest.config') }}</b>
            <span> {{ $t('functionalTest.config_1') }} {{ selectedDevice.length }}{{ $t('functionalTest.config_2') }} {{ selectedTestSet.length }} {{ $t('functionalTest.config_3') }} {{ uniqueSelectedTestSetJobs.length }} {{ $t('functionalTest.config_5') }} </span>
          </FormItem>
          <FormItem>
            <b slot="label">{{ $t('functionalTest.selDev') }}</b>
            <ButtonGroup>
              <Button v-for="device in selectedDevice"
                      @click="showDeviceDetail=true;$refs.deviceDetail.refresh(device.id)">
                {{ device.device_name }}
              </Button>
            </ButtonGroup>
          </FormItem>
          <FormItem>
            <b slot="label">{{ $t('functionalTest.set') }}</b>
            <ButtonGroup>
              <Button v-for="item in selectedTestSet">
                {{ item.title }}
              </Button>
            </ButtonGroup>
          </FormItem>
        </Form>
      </Card>
      <Row type="flex" justify="center" style="margin-top: 32px;">
        <Button type="primary" style="minWidth: 80px;" @click="backToPageChooseJob">{{ $t('public.btn_prev') }}</Button>
        <Button type="primary" style="minWidth: 80px; margin-left:32px;" @click="complete(true)">
          {{ $t('functionalTest.complete') }}
        </Button>
      </Row>
    </div>

    <Drawer v-model="showJobDetail" :draggable="true" :closable="false" width="50">
      <comp-job-detail ref="jobDetail" @closeDrawer="closeDrawer"></comp-job-detail>
    </Drawer>
    <Spin size="large" fix v-if="showLoading"></Spin>
    <Modal v-model="showBeforeSelect" :closable="false" :mask-closable="false" :footer-hide="true" width="450">
      <p style="margin: 10px 0;">{{ $t('functionalTest.typeTit') }}：</p>
      <Select v-model="selectCabinetType" title="CabinetType">
        <Option v-for="item in cabinetTypeList" :value="item" :label="item" :key="item"></Option>
      </Select>
      <Row type="flex" justify="end" style="margin-top: 30px;">
        <Button type="text" @click="onBackClick">{{ $t('public.btn_cancel') }}</Button>
        <Button type="primary" @click="onCabinetTypeClick">{{ $t('public.btn_ok') }}</Button>
      </Row>
    </Modal>

    <Modal v-model="showErrorInner" :closable="false" :mask-closable="false" :footer-hide="true" width="60">
      <Icon type="ios-help-circle" style="color: #ff9900;float: left;margin: 15px 10px 0 0;" size="24"/>
      <p style="margin: 15px 0;font-size: 16px">{{ $t('functionalTest.runError') }}</p>
      <Row>{{ $t('functionalTest.errTit') }}：</Row>
      <Row style="margin: 10px 0">
        <Button v-for="item in errorInnerList" @click="getJobConnection(item.job_label,item.job_name)">
          {{ item.job_name }}
        </Button>
      </Row>
      <p>{{ $t('functionalTest.errTit_2') }}</p>
      <Row type="flex" justify="end" style="margin-top: 30px;">
        <Button type="text" @click="showErrorInner=false">{{ $t('public.btn_cancel') }}</Button>
        <Button type="primary" @click="continueCreated">{{ $t('functionalTest.continue') }}</Button>
      </Row>
    </Modal>

    <Modal v-model="showJobConnectionModal" :fullscreen="true" :transfer="false" :closable="false">
      <comp-inner-job-connection ref="innerJobConnection"></comp-inner-job-connection>
      <div slot="footer">
        <Button type="primary" @click="showJobConnectionModal = false">{{ $t('public.btn_close') }}</Button>
      </div>
    </Modal>

    <Modal v-model="showDeviceDetail" transfer :closable="false" footer-hide :styles="{top: '16px'}">
      <comp-device-detail ref="deviceDetail"></comp-device-detail>
    </Modal>
  </Card>
</template>

<script>
import CompDeviceList from "../components/CompDeviceList";
import CompDeviceDetail from "./CompDeviceDetail";
import CompFilter from "../components/CompFilter";
import CompJobList from "../components/CompJobList";
import CompJobDetail from "../components/CompJobDetail"
import CompTestSetSelectView from "../components/CompTestSetSelectView"
import CompInnerJobConnection from "../components/CompInnerJobConnection"
import CompCreatFunctionalTestExcelImport from "../components/CompCreatFunctionalTestExcelImport.vue"
import config from "../lib/config";
import utils from "../lib/utils";
import main from "../main";


export default {
  components: {
    CompJobList,
    CompDeviceList,
    CompFilter,
    CompJobDetail,
    CompTestSetSelectView,
    CompInnerJobConnection,
    CompDeviceDetail,
    CompCreatFunctionalTestExcelImport,
  },
  data() {
    return {
      current: -1,
      // Page "Choose device"
      showSelectDeviceModal: false,
      selectedDevice: [],
      // Page "Choose job"
      jobRequestQueue: [],
      jobRequestSource: this.$ajax.CancelToken.source(),
      selectedJob: [],
      // Page "Fill info"
      tboardName: "",
      tboardRepeatTime: 1,
      showJobDetail: false,
      disableFlag: true,
      showLoading: false,
      showBeforeSelect: true,
      selectCabinetType: "",
      cabinetTypeList: [],
      propCabinetType: "",
      groupType: 1,
      selectedTestSet: [],
      selectedTestSetJobs: [],
      uniqueSelectedTestSetJobs: [],
      showJobConnectionModal: false,
      showErrorInner: false,
      errorInnerList: [],
      continueLabelList: [],
      userId: "",
      //已选定的device和job 的label集合
      deviceLabelList: [],
      jobLabelList: [],
      isRandom: false,
      showDeviceDetail: false,
      isInputJobParams: false,
      jobParams: "",
    }
  },
  methods: {
    // Page "Choose device"
    getDeviceSelection(selection) {
      this.selectedDevice = selection
      this.disableFlag = selection.length <= 0;
    },
    onSelectDeviceModalRowClick(data, index) {
      this.$refs.selectDevice.toggleSelect(index)
    },
    toPageChooseJob() {
      if (this.selectedDevice.length > 0) {
        let ids = []
        this.selectedDevice.forEach(item => {
          ids.push(item.id)
        })
        this.$ajax.get("api/v1/cedar/checkout_device/?devices=" + ids.join(","))
            .then(response => {
              if (response.data.length === 0) {
                this.current = 1
                this.$nextTick(function () {
                  if (this.selectedJob.length > 0) {
                    this.$refs.jobSelectedList.refreshWithData(this.selectedJob)
                  }
                })
              } else {
                let list = response.data.join(",")
                this.$Modal.confirm({
                  title: this.$t('functionalTest.checkDev'),
                  content: this.$t('functionalTest.checkDev_1') + list + this.$t('functionalTest.checkDev_2'),
                })
              }
            })
            .catch(error => {
              if (config.DEBUG) console.log(error)
              this.$Message.error(this.$t('functionalTest.checkDevErr'))
            })
      } else {
        this.$Message.warning(this.$t('functionalTest.delTit'));
      }
    },
    onDefaultJobList(defaultSelection) {
      this.$refs.jobList.refreshWithParam("&" + this.selectedDetail(defaultSelection))
    },
    // Page "Choose job"
    selectedDetail(selected) {
      let conditions = []
      Object.keys(selected).forEach(key => {
        let condition = []  // store id data like [1,2,3]
        if (key === "type") {    //key = cabinet_type时，condition=>name
          selected[key].forEach(item => {
            condition.push(item.type)
          })
        } else {
          selected[key].forEach(item => {
            condition.push(item.id)
          })
        }

        // 不统一的命名额外处理
        if (key === "job_test_area") key = "test_area"
        else if (key === "phone_model") key = "phone_models"
        else if (key === "reefuser") key = "author"

        condition.forEach(item => {
          item = key + "__id=" + item
        })

        let conditionStr = ""
        if (key === "type") {
          conditionStr = "cabinet_type__in=ReefList[" + condition.join("{%,%}") + "]"
        } else {
          conditionStr = key + "__id__in=" + "ReefList[" + condition.join("{%,%}") + "]"
        }
        conditions.push(conditionStr)
      })

      let param = conditions.join("&")
      return param
    },
    onJobFilterChange(selected) {
      this.$refs.jobList.refreshWithParam("&" + this.selectedDetail(selected))
    },
    selectJob() {
      this.$refs.jobSelectedList.refreshWithData(_.cloneDeep(this.$refs.jobSelectedList.getData().concat(this.$refs.jobList.getSelection())))
      this.selectedJob = this.$refs.jobSelectedList.getData()
      this.$refs.jobList.resetJobList()
    },
    toPageFillInfo() {
      this.selectedJob = this.$refs.jobSelectedList.getData()
      if (this.selectedJob.length > 0) {
        this.current = 2
      } else {
        this.$Message.warning(this.$t('functionalTest.selTit'));
      }
    },
    toPageFillInfoNext(jobs, selectSet) {
      this.selectedTestSet = selectSet
      this.selectedTestSetJobs = jobs
      this.uniqueSelectedTestSetJobs = [...new Set(this.selectedTestSetJobs)]
      this.current = 3
    },
    backToPageChooseDevice() {
      this.current = 0
      if (this.selectedDevice.length === 0)
        this.disableFlag = true;
      this.$nextTick(function () {
        this.$refs.selectDevice.setSelection(this.selectedDevice)
      })
    },
    // Page "Fill info"
    complete(flag) {
      if (config.DEBUG) {
        console.log(this.selectedDevice)
        console.log(this.selectedJob)
        console.log(this.tboardName)
        console.log(this.tboardRepeatTime)
        console.log(this.isInputJobParams)
        console.log(this.jobParams)
      }
      if (this.tboardRepeatTime === null) {
        this.$Message.warning(this.$t('functionalTest.enterNum'))
      } else {
        this.showLoading = true;
        let deviceList = [];
        this.selectedDevice.forEach(device => {
          deviceList.push(device.device_label);
        })
        this.deviceLabelList = deviceList
        let jobList = [];
        this.selectedJob.forEach(job => {
          for (let i = 0; i < job.counter; i++) {
            jobList.push(job.job_label);
          }
        })
        if (flag)   //测试集合并过来的用例
          jobList = this.selectedTestSetJobs
        this.jobLabelList = jobList

        let testGatherList = []
        this.selectedTestSet.forEach(item => {
          testGatherList.push(item.title);
        })
        testGatherList = [...new Set(testGatherList)] //去重
        let request_insert_thoard_data;
        request_insert_thoard_data = {
          device_label_list: this.deviceLabelList,
          job_label_list: this.jobLabelList,
          repeat_time: this.tboardRepeatTime,
          board_name: this.tboardName,
          job_random_order: this.isRandom,
          test_gather_name: testGatherList.join(","),
          owner_label: this.userId
        }
        //加入用例的输入参数
        if (this.isInputJobParams)
          request_insert_thoard_data.jobParams = this.jobParams
        utils._initDate();
        this.$ajax
            .post("api/v1/coral/insert_tboard/ ", request_insert_thoard_data)
            .then(response => {
              this._responseHandle(response)
            })
            .catch(error => {
              if (config.DEBUG) console.log(error)
              this.showLoading = false;
              if (error.response.status === 400) {
                if (error.response.data.error_job_name_list) {
                  this.errorInnerList = error.response.data.error_job_name_list.filter(item => {
                    return item.job_type === "InnerJob"
                  })
                  this.continueLabelList = error.response.data.correct_job_label_list
                  this.showErrorInner = true
                  return
                }
                if (error.response.data.data_info !== undefined) {
                  this.$Message.error({content: error.response.data.description, duration: 7})
                }
              } else if (error.response.status >= 500) {
                this.$Message.error(this.$t('public.error_500'))
              } else
                this.$Message.error({content: error.response.data.description, duration: 7})
            })
      }
    },
    _responseHandle(response) {
      let str = ""
      if (response.data.fail_cabinet) {
        response.data.fail_cabinet.forEach(item => {
          str = str + item + this.$t('functionalTest.err_1')
        })
      }
      let root = this
      if (response.data.status === "fail") {
        this.$Modal.error({
          title: this.$t('functionalTest.err_2'),
          content: str
        })
      } else if (response.data.status === "warning") {
        this.$Modal.warning({
          title: this.$t('functionalTest.err_3'),
          content: str,
          onOk() {
            root.$router.push({
              name: "tboard-management",
            })
          }
        })
      } else if (response.data.status === "success") {
        this.$Message.success(this.$t('functionalTest.success'))
        this.$router.push({
          name: "tboard-management",
        })
      }
      this.showLoading = false;
    },
    backToPageChooseJob() {
      if (this.current === 3) {
        let _this = this
        this.$Modal.confirm({
          title: this.$t('public.modal_info'),
          content: this.$t('functionalTest.modalContent'),
          onOk() {
            _this.current = 1
            _this.$nextTick(function () {
              _this.$refs.jobSelectedList.refreshWithData(this.selectedJob)
            })
          }
        })
      } else {
        this.current = 1
        this.$nextTick(function () {
          this.$refs.jobSelectedList.refreshWithData(this.selectedJob)
        })
      }
    },
    JobOnRowClick(row) {
      this.showJobDetail = true;
      this.$refs.jobDetail.refresh(row.id)
    },
    closeDrawer(flag) {
      this.showJobDetail = flag;
    },
    onBackClick() {
      this.$emit("on-back-click")
    },
    getCabinetTypeList() {
      this.$ajax.get('api/v1/cedar/get_cabinet_type_info/')
          .then(response => {
            this.cabinetTypeList = response.data
          }).catch(error => {
        if (config.DEBUG) console.log(error)
        this.$Message.error({content: this.$t('functionalTest.getFail') + error.response.data.message, duration: 6})
      })
    },
    onCabinetTypeClick() {
      if (this.selectCabinetType === "") {
        this.$Message.warning(this.$t('functionalTest.cabinetTit'))
        return
      }
      this.current = 0
      this.propCabinetType = this.selectCabinetType
      this.showBeforeSelect = false
    },
    //继续下发剩下的用例做任务
    continueCreated() {
      this.showLoading = true;
      this.showErrorInner = false
      this.$ajax
          .post("api/v1/coral/insert_tboard/ ", {
            device_label_list: this.deviceLabelList,
            job_label_list: this.continueLabelList,
            repeat_time: this.tboardRepeatTime,
            board_name: this.tboardName,
            owner_label: this.userId
          })
          .then(response => {
            this._responseHandle(response)
          }).catch(error => {
        if (config.DEBUG) console.log(error)
        this.showLoading = false
        this.$Message.error({content: this.$t('functionalTest.err_5'), duration: 3})
      })
    },
    //查看缺少资源的 innerJob 对应关联的 普通job
    getJobConnection(label, name) {
      this.showJobConnectionModal = true
      this.$refs.innerJobConnection.setInnerName(name)
      this.$refs.innerJobConnection.refresh(label, this.jobLabelList)
    },
    autoResize() {
      const textarea = this.$refs.textarea;
      // 重置高度，防止每次输入时高度叠加
      textarea.style.height = "auto";
      // 根据内容自适应高度
      textarea.style.height = `${textarea.scrollHeight}px`;

      // 限制最大高度，超出时显示滚动条
      if (textarea.scrollHeight > 200) {
        textarea.style.overflowY = "scroll"; // 显示滚动条
        textarea.style.height = "200px"; // 限制最大高度
      } else {
        textarea.style.overflowY = "hidden"; // 隐藏滚动条
      }
    },
  },
  created() {
    this.getCabinetTypeList()
    this.userId = sessionStorage.getItem('id');
  }
}
</script>

<style scoped>

/* 继承全局 input 样式，确保一致的边框阴影等效果 */
.custom-textarea {
  width: 100%;
  min-height: 40px;
  padding: 2px 7px;
  border: 1px solid #dcdee2;
  color: #515a6e;
  border-radius: 4px;
  resize: none; /* 禁用用户手动调整大小 */
  box-sizing: border-box;
  transition: border-color 0.3s ease, box-shadow 0.3s ease;
  overflow-y: hidden; /* 初始状态下隐藏滚动条 */

  &:hover {
    border-color: #1bbc9c; /* 鼠标移入时改变边框颜色 */
  }

  &:focus {
    border-color: #1bbc9c; /* 鼠标点击时改变边框颜色 */
    /* box-shadow: 0 0 5px rgba(102, 177, 255, 0.5); 焦点状态时的阴影效果 */
    box-shadow: 0 0 6px rgba(0, 0, 0, .2); /* 焦点状态时的阴影效果 */
    outline: none; /* 移除默认 outline */
  }

  /* 鼠标移开或失去焦点时恢复默认样式 */
  &:not(:hover):not(:focus) {
    border-color: #dcdee2; /* 恢复默认边框颜色 */
    box-shadow: none; /* 恢复默认无阴影 */
  }

  &::placeholder {
    color: #c5c8ce;
  }

}
</style>
