<template>
    <div>
      <Row type="flex">
        <Col span="8" :style="{ paddingRight: '5px', paddingLeft: '1px' }">
          <div class="container_left_2">
            <b>{{$t('testSetSelView.tit')}}</b>
            <Tree v-if="showTree" ref="tree" :data="treeData" show-checkbox @on-check-change="onTreeSelect" style="width: 100%;"></Tree>
            <p v-else style="color: #FF9900;margin-top: 10px">{{$t('public.noData')}}</p>
          </div>
        </col>
        <Col span="2" :style="{ paddingRight: '5px', paddingLeft: '5px' }">
          <Row type="flex" justify="center" style="margin-top: 48px;">
            <Button @click="addSelectedTestGather">
              {{ $t('public.btn_add') }}
              <Icon type="ios-arrow-forward"/>
            </Button>
          </Row>
        </Col>
        <Col span="14" :style="{ paddingRight: '1px', paddingLeft: '5px' }">
          <Row style="text-align: right;">
            <Table border :columns="columns" :data="tableData" @on-cell-click="onCellClick">
              <template slot-scope="{row, index}" slot="counter">
                <InputNumber style="width: 65px" :min="1" :max="10" v-model="tableData[index].counter"></InputNumber>
              </template>
              <template slot-scope="{row, index}" slot="delete">
                <Button shape="circle" type="default" icon="md-trash" @click="deleteRow(index)">
                </Button>
              </template>
            </Table>
          </Row>
          <Row style="text-align: center; margin-top: 30px;">
            <Button style="margin-right: 20px;width: 90px;" @click="onBack">{{$t('public.btn_prev')}}</Button>
            <Button type="primary" @click="nextStep" :loading="showLoadingBtn">{{$t('public.btn_next')}}({{tableData.length}})</Button>
          </Row>
        </Col>
      </Row>
      <Modal v-model="showViewModal" width="90" :mask-closable="false" :footer-hide="true">
        <div v-if="showViewModal">
          <Row style="text-align-last: center;margin-bottom: 15px;">
            <h2>{{$t('testSetList.test')}}：{{ viewName }}</h2>
          </Row>
          <comp-filter-switch ref="filterSwitch" :prop-test-gather="viewId" @on-url-change="onJobFilterParams"></comp-filter-switch>
          <comp-test-set-job-table ref="testSetJobList" :prop-show-remove="true" :prop-multi-select = "false" ></comp-test-set-job-table>
        </div>

      </Modal>
    </div>
</template>

<script>
    import config from "../lib/config"
    import utils from "../lib/utils";
    import CompTestSetJobTable from "../components/CompTestSetJobTable"
    import CompFilterSwitch from "@/components/CompFilterSwitch.vue";

    export default {
        components:{CompFilterSwitch, CompTestSetJobTable },
        data(){
            return{
                treeData: [ ],    // 存放全部测试集的树数据
                selectedSet:[],   // 存放树结构中被选中的测试集
                showLoadingBtn:false,
                showTree:true,
                selectedTestGather:[], // 存放所有被选中的测试集id
                showViewModal:false,  // 展示用例详情
                columns:[
                  {
                    title: '运行次数',
                    key: 'counter',
                    slot: 'counter',
                    width:100,
                    align: "center"
                  },
                  {
                    title: this.$t('testSetList.name'),
                    key: 'title'
                  },
                  {
                    title: this.$t('testSetList.job_count'),
                    width: 100,
                    key: 'job_count',
                    align: "center"
                  },
                  {
                    title: this.$t('testSetList.cabinet_version_list'),
                    key: 'cabinet_version_list',
                    width:140
                  },
                  {
                    title:this.$t('testSetList.action'),
                    key:"action",
                    width:120,
                    align: 'center',
                    render: (h, params) => {
                      return h('div', [
                        h('div', {
                          style: {
                            color:"#1bbc9c",
                            padding:"15px 0",
                            cursor:"pointer"
                          },
                        }, this.$t('testSetList.see'))
                      ]);
                    }
                  },
                  {
                    title: '删除',
                    key:'delete',
                    align: "center",
                    slot: 'delete',
                    width:80
                  }
                ],
                tableData:[],     // 存放被选中测试集的表数据
                testSetsInfo:{},    // 存放所有测试集的详情信息
            }
        },
        methods:{
            refresh(){
                this.$ajax.all([
                    this.$ajax.get("api/v1/cedar/test_gather/?fields=id,name,job_count,cabinet_version&ordering=-update_time"),
                    this.$ajax.get("api/v1/cedar/test_project/?fields=id,name,test_gather_count,test_gather.id,test_gather.name,test_gather.job_count"),
                ]).then(this.$ajax.spread((all_resp,project_resp) => {
                    //  处 理 全 部 测 试 集
                    let data = all_resp.data.test_gather
                    // 去除空的测试集
                    data = data.filter(item=>{
                        return item.job_count>0
                    })
                    let children = []
                    data.forEach((item)=>{
                        children.push({
                            id:item.id,
                            title:item.name
                        })
                        this.$set(this.testSetsInfo, item.id, {
                            id:item.id,
                            title:item.name,
                            job_count:item.job_count,
                            cabinet_version_list:item.cabinet_version["cabinet_version_list"].join(","),
                            counter:1
                        })
                        // 异步获取 job_count 并更新
                        this.$ajax.get("api/v1/cedar/get_job_sequence/" +
                            "?fields=id,job_name" +
                            "&testgather=" + item.id
                        ).then(response => {
                          let job_count = parseInt(response.headers["total-count"]);
                          // 确保 Vue 响应式更新 job_count
                          this.$set(this.testSetsInfo[item.id], "job_count", job_count);
                        }).catch(error => {
                          if (config.DEBUG) console.log(error);
                          this.$Message.error({
                            content: this.$t('testSetList.err') + error.response.data.description,
                            duration: 6
                          });
                        });

                    })
                    // 处理项目集
                    let project = project_resp.data.test_project
                    // 去除项目集中空的测试集
                    project.forEach(pro=>{
                      pro.test_gather = pro.test_gather.filter(item=>{
                        return item.job_count>0
                      })
                    })
                    // 去除空的项目集
                    project = project.filter(item=>{
                      return item.test_gather.length>0
                    })


                    let projectData = []
                    project.forEach(item=>{
                        let projectChildren = []
                        item.test_gather.forEach(test=>{
                            projectChildren.push({
                                id:test.id,
                                title:test.name
                            })
                        })
                        projectData.push({
                            title: item.name,
                            expand: false,
                            children: projectChildren
                        })
                    })

                    this.treeData = [{
                        title: this.$t('testSetManagement.allTestSet'),
                        expand: true,
                        children: children
                    }].concat(projectData)
                    this.showTree = this.treeData[0].children.length > 0;
                }))
                .catch(error=>{
                    if (config.DEBUG) console.log(error)
                    this.$Message.error({content:this.$t('testSetSelView.getErr'),duration:5})
                })
            },
            onTreeSelect(select,item){
              // 这里的select是指所有被选中的测试集，包括测试项目，通过item.expand===undefined过滤出所有的测试集
                this.selectedSet = select.filter(item=>{
                    return item.expand === undefined
                })
            },
            onJobFilterParams(params){
              this.$refs.testSetJobList._setUrlParam(params)
              this.$refs.testSetJobList.onPageChange(1)
            },
            addSelectedTestGather(){
                // 点击添加后，将this.selectSet中的测试集添加到表数据中，允许重复添加
                this.selectedSet.forEach(item=>{
                  this.tableData.push(this.testSetsInfo[item.id])
                })
                this.selectedSet=[]
                this.refresh()
            },
            deleteRow(index) {
              this.tableData.splice(index, 1)
            },
            nextStep(){
                if(this.tableData.length===0){
                    this.$Message.warning(this.$t('testSetSelView.selOne'))
                    return
                }
                this.showLoadingBtn = true
                let ids = []
                this.tableData.forEach(item => {
                  for (let i = 0; i < parseInt(item.counter); i++) {
                    ids.push(item.id);  // 根据 counter 重复添加 id
                  }
                })
                this.$ajax.post('api/v1/cedar/merge_test_gather/',{
                    test_gathers:ids
                }).then(response=>{
                    this.showLoadingBtn = false
                    this.$emit("on-next-step",response.data.job_label_list,this.tableData)
                }).catch(error=>{
                    this.showLoadingBtn = false
                    if(config.DEBUG) console.log(error)
                    this.$Message.error({content:this.$t('testSetSelView.error')+error.response.data.description,duration:6})
                })
            },
            onBack(){
                let _this = this
                this.$Modal.confirm({
                    title:this.$t('public.modal_info'),
                    content:this.$t('testSetSelView.modalTit'),
                    onOk(){
                        _this.$emit("on-back")
                    }
                })
            },
            // 点 击 某 一 个 单 元 格
            onCellClick(row,column){
              if(column.key==="action"){
                event.stopPropagation()
                this.showViewModal = true
                this.viewName = row.title
                this.viewId = row.id
                this.jobNumbers = 0
                this.$nextTick(function () {
                  this.$refs.testSetJobList.refresh(row.id,true)
                })
              }
            }

        },
        created(){
            this.refresh()
        }
    }
</script>

<style scoped>
    /deep/.ivu-checkbox-wrapper + span, .ivu-checkbox + span{
        text-overflow: ellipsis;
        width: 90%;
        overflow: hidden;
        word-wrap:break-word;
        word-break: break-word;
        white-space: normal;
        //white-space: nowrap;
        /*width: 220px;*/
        /*text-overflow:inherit;*/
        /*overflow: visible;*/
        /*white-space: pre-line;*/
    }
    /deep/.ivu-page:after{
        display: none;
    }
    .container_left{
        float: left;
        width: 300px;
        padding: 10px;
        max-height: 1000px;
        overflow: auto;
        border: 1px solid #dcdcdc;
    }
    .container_left_2{
        float: left;
        width: 100%;
        padding: 10px;
        max-height: 1000px;
        overflow: auto;
        border: 1px solid #dcdcdc;
    }
    .container_right{
        margin-left: 310px;
    }
</style>
