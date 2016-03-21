
API前缀 10.2.28.83

# 一、展示系统API #

# （1）车辆ID查询 #
   **Request**：  
>     -path:/api/cars/information  
>     -Method：Post  
>     -headers：begin_time 查询的起始时间  
>     -body：车辆ID组成的json数组 
 
   **Response**：返回json数组，是在begin_time时刻对应车辆ID的相关信息  
    -body：json数组的每一项对应数据库的一条记录，相应字段名：  
>             ：carID  
>            ：longitude  
>            ：latitude  
>            ：state 出租车的状态  
>             :node1 监测点1  
>             ：node2 监测点2  
>             ：data  日期  
>             ：speed  
>            ：direction  
>             ：road   道路名称  
>              ：roadID  
>              ：zhengfan
         

# （2）道路ID查询 #
**Request**： 
>     -path：/api/roads/information  
>     -Method:Get  
>     -headers:  
>             begin_time 查询起始时间  
>             page 时间片个数，5s为一个时间片   
>             road 查询道路的ID  

**response**：  

>     -body:返回json数组，是从begin_time到page*5时间段内所有的车辆信息  


# （3）分区ID查询 #