<template xmlns="http://www.w3.org/1999/html">
    <div>
        <Table ref="table" :columns="columns" :data="data" border >
            <template slot-scope="{ row, index }" slot="actions">
                <Button type="text" @click="moveUp(index)" :disabled="row.index === 1">
                    <Icon type="md-arrow-up" :size="25" class="custom-icon" :class="{ 'disabled-icon': row.index === 1 }" />
                </Button>
                <Button type="text" :disabled="row.index === dataTotal" @click="moveDown(index)">
                    <Icon type="md-arrow-down" :size="25" class="custom-icon" :class="{ 'disabled-icon': row.index === dataTotal }" />
                </Button>
            </template>
        </Table>
        <Page :total="dataTotal" :current="currentPage" :page-size="pageSize" simple @on-change="onPageChange" style="margin-top:20px;text-align: center "/>
    </div>
</template>

<script>
    import config from "@/lib/config";
    import utils from "@/lib/utils";

    const getJobSerializer =  [
        {
            id: "number",
            job_label: "string",
            job_name: "string",
            job_type:"string",
            test_area: [
                {
                  id: "number",
                  description: "string"
                }
            ],
            author:{
                username:"string"
            },
            custom_tag: [
                {
                  id: "number",
                  custom_tag_name: "string"
                }
            ],
            cabinet_type: "string",
            process_time:"string",
            job_exec_sequence: "number",
            job_exec_sequence_id: "number"
        }
    ]

    export default {
        props: {
          viewId: {
            type: Number, // 这里的类型应该和父组件传递的数据类型匹配
            required: true // 如果该 `prop` 是必须的，可以加上 `required: true`
          }
        },
        data(){
            return {
                columns: [
                    {
                        title: this.$t('testSetList.sequence'),
                        align: "center",
                        width: 80,
                        key:"index"
                    },
                    {
                        title: this.$t('jobList.job_name'),
                        key: "job_name",
                        minWidth:420
                    },
                    {
                        title: this.$t('jobList.job_type'),
                        key: "job_type"
                    },
                    {
                        title: this.$t('jobList.display_job_test_area'),
                        key: "display_job_test_area"
                    },
                    {
                        title: this.$t('jobList.display_custom_tag'),
                        key: "display_custom_tag"
                    },
                    {
                        title: this.$t('testSetJobTable.process_time'),
                        key: "process_time",
                    },
                    {
                        title: this.$t('filter.type'),
                        key: "cabinet_type"
                    },
                    {
                        title: this.$t('jobList.username'),
                        key: "username",
                    },
                    {
                        title: this.$t('jobList.updated_time'),
                        key: "updated_time",
                    },
                    {
                        title: this.$t('testSetList.action'),
                        align: "center",
                        slot: "actions",
                        width:160
                    }
            ],
                data:[],
                originData:[],
                modifiedData:{},
                urlParam:"",
                dataTotal:0,
                currentPage:1,
                testSetId:null,
                pageSize:config.DEFAULT_PAGE_SIZE,
                offset:0
            }
        },
        methods:{
            _setUrlParam(param){
                this.urlParam = param
            },
            refresh(id,reset){
                if(reset){
                    this.offset = 0
                    this.currentPage = 1
                }
                this.modifiedData = {}
                this.testSetId = id
                this.$ajax.get("api/v1/cedar/get_job_sequence/" +
                    "?fields=id,job_name," +
                    "job_type," +
                    "case_number," +
                    "priority," +
                    "test_area," +
                    "test_area.id," +
                    "test_area.description," +
                    "custom_tag," +
                    "custom_tag.id," +
                    "custom_tag.custom_tag_name," +
                    "author,author.username," +
                    "updated_time," +
                    "process_time," +
                    "cabinet_type" +
                    "&testgather=" + id +
                    this.urlParam)
                    // "&limit=" + this.pageSize +
                    // "&offset=" + this.offset)
                    .then(response=>{
                        this.dataTotal = parseInt(response.headers["total-count"])
                        this.originData = utils.validate(getJobSerializer, response.data.jobs)
                        this.data = this.originData.slice(this.offset, this.offset + this.pageSize)
                        this.originData.forEach((job, i) =>{
                            job.index = i+1
                        })
                        this.data.forEach(job => {
                            let job_test_areas = []
                            job.test_area.forEach(job_test_area => {
                              job_test_areas.push(job_test_area.description)
                            })
                            let custom_tags = []
                            job.custom_tag.forEach(custom_tag => {
                              custom_tags.push(custom_tag.custom_tag_name)
                            })

                            job.display_job_test_area = job_test_areas.join(', ')
                            job.display_custom_tag = custom_tags.join(', ')
                            job.username = job.author.username

                            if( job.job_type === "Joblib" )
                              job.job_type = this.$t('jobList.Joblib')
                            else if( job.job_type === "InnerJob" )
                              job.job_type = this.$t('jobList.InnerJob')
                            else if( job.job_type === "PerfJob" )
                              job.job_type = this.$t('jobList.PerfJob')

                            if(job.process_time){
                              //计算分钟数
                              let minutes=Math.floor(job.process_time/60)
                              //计算相差秒数
                              let leave=job.process_time%60    //计算分钟数后剩余的毫秒数
                              let seconds=Math.round(leave)
                              job.process_time = minutes+" min "+seconds+" s"
                            }else
                              job.process_time = this.$t('testSetJobTable.noData')
                        })
                    }).catch(error=> {
                        if (config.DEBUG) console.log(error)
                        this.$Message.error(this.$t('testSetJobTable.error_1'))
                    })
            },
            onPageChange(page) {
                this.offset = this.pageSize * (page-1)
                this.currentPage = page
                this.data = this.originData.slice(this.offset, this.offset + this.pageSize)
            },
            moveUp(index) {
                let currentItem = this.originData[this.data[index].index-1]
                if (currentItem.index === 1) return;
                let prevItem = this.originData[currentItem.index-2];

                // 交换 job_exec_sequence
                [currentItem.job_exec_sequence, prevItem.job_exec_sequence] =
                    [prevItem.job_exec_sequence, currentItem.job_exec_sequence];

                // 交换 序号
                [currentItem.index, prevItem.index] =
                    [prevItem.index, currentItem.index];

                // 记录修改
                this.modifiedData[currentItem.job_exec_sequence_id] = currentItem.job_exec_sequence;
                this.modifiedData[prevItem.job_exec_sequence_id] = prevItem.job_exec_sequence;

                // 重新排序
                this.sortDisplayedData();
            },

            moveDown(index) {
                let currentItem = this.originData[this.data[index].index-1]
                if (currentItem.index === this.originData.length) return;
                let nextItem = this.originData[currentItem.index];

                // 交换 job_exec_sequence
                [currentItem.job_exec_sequence, nextItem.job_exec_sequence] =
                    [nextItem.job_exec_sequence, currentItem.job_exec_sequence];

                // 交换 序号
                [currentItem.index, nextItem.index] =
                    [nextItem.index, currentItem.index];

                // 记录修改
                this.modifiedData[currentItem.job_exec_sequence_id] = currentItem.job_exec_sequence;
                this.modifiedData[nextItem.job_exec_sequence_id] = nextItem.job_exec_sequence;

                // 重新排序
                this.sortDisplayedData();
            },

            sortDisplayedData() {
                this.originData.sort((a, b) => a.index - b.job_exec_sequence);
                this.data = this.originData.slice(this.offset, this.offset + this.pageSize)
            },

        },

        mounted() {
            this.refresh(this.viewId);
        },

        watch: {
            viewId(newVal) {
              this.viewId = newVal
              this.refreshData(); // 当 viewId 变化时，重新调用方法
            }
        }
    }

</script>


<style>
    .custom-icon {
        color: #1bbc9c;
        transition: color 0.3s ease;
    }

    .custom-icon:hover {
        color: #ff9900;
    }

    .disabled-icon {
        color: #ccc !important;
        cursor: not-allowed;
    }

    button:focus, .custom-icon:focus {
        outline: none !important; /* 移除默认的聚焦边框 */
        box-shadow: none !important; /* 移除点击后的阴影 */
    }

</style>
