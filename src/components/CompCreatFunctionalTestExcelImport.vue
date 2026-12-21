<template>
    <div>
        <Divider />
        <Row :gutter="48" align="top">
            <Col span="12">
                <div>                       
                    <Upload
                        ref="upload"
                        type="drag"
                        multiple
                        :before-upload="handleBeforeUpload" 
                        :show-upload-list="false"
                        action="#"
                        style="border: #999;">
                        <Icon type="ios-cloud-upload" size="200" style="color: #3399ff"></Icon>
                        <p style="font-size: 14px; color:#515a6e; padding-bottom: 25px;">{{ $t('functionalTest.excel_tip4') }}</p>
                    </Upload>
                </div>
            </Col>
            <Col span="12">
                <Card  :bordered="false" dis-hover>
                  <div>
                    <div style="margin-top: 30px; margin-right: 42%;">
                      <p style="margin: 0 0 8px 0; color: #515a6e; font-size: 16px; line-height:2;">
                        {{ $t('functionalTest.excel_tip1') }}
                      </p>
                      <p style="margin-top: 20px; color: #515a6e; font-size: 16px; line-height: 1.5;">
                        {{ $t('functionalTest.excel_tip2') }}
                      </p>
                    </div>
                    <div style="margin-top: 40px; text-align: right; margin-right: 42%;">
                      <Button class="download-btn" @click="downloadTemplate"><b>{{ $t('functionalTest.excel_tip3') }}</b></Button>
                    </div>
                  </div>
                </Card>
          </Col>
        </Row>
        <Row v-show="tableData.length>0">
          <Table :columns="columns" :data="tableData" style="padding-top: 50px; font-size: 18px;" >
          </Table>
        </Row>
        <Divider v-show="tableData.length===0" />
        <Row type="flex" justify="center" style="margin-top: 32px;">
          <Button type="primary" style="minWidth: 80px;" @click="backToChooseJob">{{ $t('public.btn_prev') }}</Button>
          <Button type="primary" style="minWidth: 80px; margin-left:32px;" @click="checkTboardInfo">
            {{ $t('public.btn_next') }}
          </Button>
      </Row>
      <!-- 任务名称后缀弹窗 -->
      <Modal v-model="showDesModal" :title="$t('functionalTest.execl_add_des_title')" :closable="false" :mask-closable="false" :width="680" footer-hide class="custom-des-modal">
        <div style="padding: 20px;">
          <Input
            v-model="tboard_name_suffix"
            type="text"
            :maxlength="30"
            :placeholder="$t('functionalTest.execl_add_des_tip')"
            clearable />
        </div>
        <!-- 自定义底部按钮 -->
        <div style="text-align: right; margin-top: 25px; padding: 0 20px;">
            <Button @click="clearDesInfo" style="margin-right: 10px;">{{ $t('public.btn_back')}}</Button>
            <Button type="primary" style="margin-left: 10px;" @click="startTboard">
                {{ $t('functionalTest.complete') }}
            </Button>
        </div>
      </Modal>
      <!-- 提示信息弹窗 -->
      <Modal v-model="isModalVisible" :closable="true" :mask-closable="true" :width="800" :footer-hide="true" :title="fileName + ' ' +$t('functionalTest.execl_check_tip_title')">
        <div v-if="Array.isArray(currentTip) && currentTip.length >0">
          <ul style="padding-left:16px">
            <li v-for="(err, index) in currentTip" :key="index" style="margin-bottom: 6px; line-height: 1.6;">
              {{ index+1 }}. {{ err }}
            </li>
          </ul>
        </div>
        <div v-else>
          {{ currentTip }}
        </div>
      </Modal>
    </div>
</template>
<script>
  import utils from "../lib/utils";
  import config from "../lib/config";

  export default {
    props: {
      device: null,
      optioner: null
    },
    data() {
      return {
        columns: [
                  {
                      title: this.$t('functionalTest.excel_file_name'),
                      key: 'name',
                      minWidth: 320
                  },
                  {
                      title: this.$t('functionalTest.excel_file_size'),
                      key: 'size',
                      align: 'center',
                      render:(h, param)=>{
                        const sizeBytes= param.row.size;
                        const sizeMB = (sizeBytes / 1024 / 1024).toFixed(2)
                        return h('span', `${sizeMB} MB`)
                      }
                  },
                  {
                      title: this.$t('functionalTest.excel_file_status'),
                      key: 'status',
                      align: 'center',
                      render: (h, params) => {
                        const status = params.row.status;
                        const tip = params.row.tip;

                        if (status === true) {
                          // 校验通过
                          return h('span', { style: { display: 'flex', alignItems: 'center', justifyContent: 'center' } }, [
                            h('Icon', {
                              props: { type: 'ios-checkmark-circle' },
                              style: { color: '#2d8cf0', cursor: 'default', fontSize: '17px', marginRight: '4px' }
                            }),
                            h('span', { style: { color: '#2d8cf0' } }, this.$t('functionalTest.execl_check_ok'))
                          ]);
                        } else if (status === false) {
                          // 校验失败，可查看提示
                          return h('span', { style: { display: 'flex', alignItems: 'center', justifyContent: 'center' } }, [
                            h('Icon', {
                              props: { type: 'ios-alert' },
                              style: { color: '#808695', cursor: 'default', fontSize: '17px', marginRight: '4px' }
                            }),
                            h(
                              'span',
                              {
                                style: {
                                  color: '#808695',
                                  textDecoration: 'underline',
                                  cursor: 'pointer',
                                  transition: 'color 0.2s'
                                },
                                on: {
                                  mouseenter: (e) => e.target.style.color = '#1bbc9c',
                                  mouseleave: (e) => e.target.style.color = '#808695',
                                  click: () => {
                                    this.currentTip = params.row.fail_info && params.row.fail_info.length>0 ? params.row.fail_info : this.$t('functionalTest.execl_check_result1');
                                    this.fileName = params.row.name
                                    this.isModalVisible = true;
                                  }
                                }
                              },
                              this.$t('functionalTest.excel_file_check')
                            )
                          ]);
                        } else {
                          // status 为 null 或 undefined 时，显示正在校验
                          return h('span', { style: { color: '#5cadff' } }, this.$t('functionalTest.execl_check_status'));
                        }
                      }
                  },
                  {
                      title: this.$t('functionalTest.excel_file_action'),
                      key: 'action',
                      align: 'center',
                      render: (h, params) => {
                        return h(
                          'Button',
                          {
                            props: {
                              shape: 'circle',
                              type: 'default',
                              icon: 'md-trash'
                            },
                            class: 'trash-btn', // 加上自定义类
                            on: {
                              click: () => this.handleDelete(params.row)
                            }
                          }
                        );
                      }
                  }
                ],
        fileList: {},
        fileListID: 0,
        tempFiles: [],
        uploadErrorShown: false,
        isModalVisible: false,
        currentTip: [],
        fileName: "",
        showDesModal: false,
        tboard_name_suffix: "",
        previousSuffix:""
      };
    },
    methods: {
      // 上传前校验
      handleBeforeUpload(file) {
        // 先把文件收集起来
        this.tempFiles.push(file);

        // 用 setTimeout 确保等这一批文件都收集完再校验
        clearTimeout(this.timer);
        this.timer = setTimeout(() => {
          this.validateFiles();
          this.tempFiles = []; // 校验后清空
        }, 0);

        return false; // 阻止自动上传
      },
      validateFiles() {
        let newFiles = [];
        this.errorShown = false;

        if(this.tableData.length >= 10){
          this.$Message.error(this.$t("functionalTest.excel_upload_err4"));
          return;
        }
        // 校验数量
        if (this.tableData.length + this.tempFiles.length > 10) {
          this.$Message.error(this.$t("functionalTest.excel_upload_err2")); // 超过10个
          return;
        }
        for (let f of this.tempFiles) {
         // 校验类型
          const isExcel = f.name.endsWith(".xls") || f.name.endsWith(".xlsx");
          if (!isExcel) {
            if (!this.uploadErrorShown) {
              this.$Message.error(this.$t("functionalTest.excel_upload_err1")); // 非Excel
              this.uploadErrorShown = true;
            }
            return;
          }

          // 校验大小
          if (f.size / 1024 / 1024 > 10) {
            if (!this.uploadErrorShown) {
              this.$Message.error(this.$t("functionalTest.excel_upload_err3")); // 超10MB
              this.uploadErrorShown = true;
            }
            continue;
          }
          newFiles.push(f);
        }
        const newfilesID = []
        for (let newf of newFiles ){
          this.fileListID ++
          const fileID = this.fileListID
          this.$set(this.fileList, fileID, {
            id: fileID,   // 文件展示排序
            name: newf.name,
            size: newf.size,
            status: null,
            raw: newf
          })
          newfilesID.push(fileID)
        }
        if(newFiles.length > 0){
          this.submitFilse(newFiles, newfilesID);
        }
      },
      async submitFilse(newFiles, newfilesID){
        const formData = new FormData()
        newFiles.forEach(file =>{
          formData.append('files', file)
        })
        newfilesID.forEach(id =>{
          formData.append('filesID',id)
        })
        await this.$ajax.post("api/v1/cedar/execl_validate/", formData, {
          headers:{"Content-Type": "multipart/form-data"}
        }) .then(res => {
            const result = res.data.status;
            for (const file_id in result) {
              if (this.fileList.hasOwnProperty(file_id)) {
                const errors = result[file_id];
                if (errors.length === 0) {
                  // 校验通过
                  this.$set(this.fileList[file_id], "status", true);
                  this.$set(this.fileList[file_id], "fail_info", []);
                } else {
                  // 校验失败
                  this.$set(this.fileList[file_id], "status", false);
                  this.$set(this.fileList[file_id], "fail_info", errors);
                }
              }
            }
        }).catch(error => {
            if (config.DEBUG) console.log(error)
            this.showLoading = false
            if(error.response.status>=500)
                this.$Message.error(this.$t('public.error_500'))
            else
                this.$Message.error({content:error.response.data.description,duration:6})
        })
      },
      checkTboardInfo(){
        if (Object.keys(this.fileList).length === 0){
          this.$Modal.warning({
            title: this.$t('public.modal_info'),
            content: this.$t('functionalTest.execl_task_tip4'),
          });
          return
        }
        //判断所有的文件是否都已通过校验
        const allPassed = Object.values(this.fileList).every(item => item.status === true);
        if (!allPassed) {
          this.$Modal.warning({
            title: this.$t('public.modal_info'),
            content: this.$t('functionalTest.execl_task_tip1'),
          });
          return
        }
        if(this.device !== null && this.device.length > 1){
          this.$Modal.warning({
            title: this.$t('public.modal_info'),
            content: this.$t('functionalTest.execl_task_tip2'),
          });
          return
        }
        if(this.device === null || this.optioner === null){
          this.$Modal.warning({
            title: this.$t('public.modal_info'),
            content: this.$t('functionalTest.execl_task_tip3'),
          });
          return
        }
        this.showDesModal = true;
      },
      startTboard(){
        let deviceList = [];
        this.device.forEach(device => {
          deviceList.push(device.device_label);
        })
        let formData = new FormData()
        if(this.tboard_name_suffix !== ""){
          const filtered = this.tboard_name_suffix.replace(/[^\u4e00-\u9fa5a-zA-Z0-9_]/g, ""); 
          if (filtered !== this.tboard_name_suffix) {
            this.$Message.warning({
              content: this.$t('functionalTest.execl_add_des_tip3'),
              duration: 3
            })
            return;
          }
          formData.append('tboard_name_suffix', this.tboard_name_suffix)
        }
        formData.append('device_label_list', JSON.stringify(deviceList))
        formData.append('owner_label', this.optioner)
        // 添加所有文件的 raw
        Object.values(this.fileList).forEach(file => {
          formData.append('files', file.raw)  // key 都是 'files'
        })
        this.$ajax.post('api/v1/cedar/insert_excel_tboard/', formData, {
          headers: { 'Content-Type': 'multipart/form-data' }
        }).then(response => {
          if (response.data.status === 'success') {
            this.$Message.success(this.$t('functionalTest.success'))
            this.$router.push({
              name: "tboard-management",
            })
          } else if (response.data.description) {
            this.$Message.error({content: response.data.description, duration: 7})
          } else {
            this.$Message.error({content: response.data, duration: 7})
          }
          this.showLoading = false;
        }).catch(error=>{
          // 捕获 Chrome 的 net::ERR_UPLOAD_FILE_CHANGED
          if (error.message && error.message.includes("Network Error")) {
            console.log(1)
            this.$Modal.error({
              title: this.$t('public.modal_info'),
              content: this.$t('functionalTest.excel_task_file_changed')
            });
            return;
          }
          if (config.DEBUG) console.log(error)
              this.showLoading = false;
          if (error.response && error.response.data && error.response.data.description) {
              this.$Message.error({content: error.response.data.description, duration: 7})
            } else {
              this.$Message.error({content: error, duration: 7})
            }
          })
      },
      clearDesInfo(){
        this.tboard_name_suffix = ""
        this.showDesModal = false
      },
      handleDelete(row) {
        this.$delete(this.fileList, String(row.id))
      },
      downloadTemplate() {
        window.location.href="http://"+config.REEF_HOST+":"+config.REEF_PORT + "/media/Excel_template.xlsx";
      },
      backToChooseJob(){
        if(Object.keys(this.fileList).length == 0){
          this.$emit("on-back")
        }else{
          this.$Modal.confirm({
          title: this.$t('public.modal_info'),
          content: this.$t('functionalTest.excel_tip5'),
          onOk:()=> {
            this.$emit("on-back")
          }
        })
        }
      }
    },
    computed: {
      tableData() {
        Object.values(this.fileList).forEach(item => {
          item.status
          item.fail_info
        })
        return Object.values(this.fileList).sort((a, b) => a.id - b.id);
      }
    }
  };
</script>
<style scoped>
.download-btn {
  font-size: 16px;            /* 调大文字 */
  height: 48px;               /* 把按钮高度调高 */
  line-height: 48px;          /* 和高度一致，文字就能垂直居中 */
  padding: 0 24px;            /* 左右留白 */
  background-color: #fff;
  color: #515a6e;
  border: 1px solid #ccc;
  box-sizing: border-box;
}

.download-btn:hover {
  background-color: #1bbc9c; /* hover 蓝底 */
  color: #fff;              /* hover 白字 */
  border-color: #1bbc9c;    /* 边框随按钮变蓝 */
}

.trash-btn {
  color: #808695 !important; /* 默认灰色 */
  border: none;              /* 如果不要边框 */
}

/* 标题文本样式 */
.custom-des-modal >>> .ivu-modal-header-inner {
  font-size: 22px;
  font-weight: 500;
  color: #222;
  height: auto !important;
  line-height: 1.5 !important;
  padding-top: 10px !important;
  padding-left: 20px !important;
  padding-bottom: 0px !important;
  white-space: normal !important;
}
</style>