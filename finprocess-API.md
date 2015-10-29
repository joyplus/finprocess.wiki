
#### 1.查询所有分类，当前有三个分类（投资金额，投资周期，预期收益）
    request : http://localhost:7070/v1/lov/types

    response:  
    [  
      {  
        "Id": 1,  
        "Code": 1,  
        "Name": "投资金额",  
        "Type": 0  
      },  
      {  
        "Id": 2,  
        "Code": 2,  
        "Name": "投资周期",  
        "Type": 0  
      },  
      {  
        "Id": 3,  
        "Code": 3,  
        "Name": "预期收益",  
        "Type": 0  
      }  
    ]  


#### 2.查询分类下的所有标签,(:t 就是lov的code)
    request : http://localhost:7070/v1/lov/list/:t
    example url : http://localhost:7070/v1/lov/list/1

    response:
    [
      {
        "Id": 4,
        "Code": 0,
        "Name": "0-5万元",
        "Type": 1
      },
      {
        "Id": 5,
        "Code": 1,
        "Name": "5-10万元",
        "Type": 1
      },
      {
        "Id": 6,
        "Code": 2,
        "Name": "10-20万元",
        "Type": 1
      },
      {
        "Id": 7,
        "Code": 3,
        "Name": "20-50万元",
        "Type": 1
      },
      {
        "Id": 8,
        "Code": 4,
        "Name": "50万元以上",
        "Type": 1
      }
    ]

#### 3.查询所有投资产品，当前每个平台rate最高的产品，结果会有多个
    request url : http://localhost:7070/v1/invest/list

    response:
    [
      {
        "Id": 1868,
        "Name": "PPmoney - 短期精选理财",
        "Master_id": 2303,
        "Description": "注册就送8888元,投资送60元红包",
        "Amount_min": 100,
        "Amount_max": 0,
        "Duration_min": 1,
        "Duration_max": 0,
        "Duration_type": 2,
        "For_register": 1,
        "Rate": 25,
        "Early_terminate": 0,
        "Risk_rank": 0,
        "Master": {
          "Id": 2303,
          "Name": "PPmoney",
          "Official_url": "http://www.baidu.com/zhixin.php?url=000000aGDTfe1n7PfpQNnFG9sOHdm6fYitzMj5no0TDgcYAnm0ORoNI_YwB26kS2tDuKrh_uA6ll2ZWVmLetRYDUGZQg2pJfnltqw1sSGe4W4f7Rde0i982qX4n82025pQEKQDc.7b_ifkR5QZWY8BHCwKZWHaqhWKY5BWJI64qt7jHzk8sHfGmqx-OcO3ZgKfYt8-P1tA-W4xMl32AM-9I7fH7fmzU-PHV2XgZJyAp7WIugElf.THdsnMKxnHfYPHbvPjD4n6KYTh7buy-b5Hm4njD0mvq1I7qzmy4o5H00TLNBTy-b5HDYPjR4PWfkrHcsP1bvnHf4nj60ugw4TARqnHD0uy-b5H00uyw-TvPGujYs0AP_pyPogLw4TARqn6KsUWYk0Zw-ThdGUh7_5H00XMfqTZn0TZ0q0A7bpyfqnWRLnjDkn1bsnHf0pgPxIv-zuyk-TLnqn0K-XZfqmyPWugP1NZ-suHGVTj_eTZuGujCkPjfdn1cdnjm1n1mknHT1njTzr1VGTduHRjCsr1VsThqbIyPYNZ-suHC1nH0zr1VYTLPGujCs0APzm1YkrHf3r0",
          "Product_description": "注册就送8888元,投资送60元红包",
          "Invest_area": "",
          "Duration_description": "",
          "Platform_est_rate": 0,
          "Platform_min_amount": 0,
          "Platform_icon_url": "http://t12.baidu.com/it/u=3113540738,2486375800&fm=58",
          "Risk_rank": 0
        }
      },
      {
        "Id": 1896,
        "Name": "三分贷  - 中小企业短期资金周转稳健型-AAA",
        "Master_id": 2321,
        "Description": "车辆抵押，投资有保障，放心理财，收益高上高",
        "Amount_min": 100,
        "Amount_max": 0,
        "Duration_min": 3,
        "Duration_max": 0,
        "Duration_type": 2,
        "For_register": 1,
        "Rate": 22,
        "Early_terminate": 2,
        "Risk_rank": 0,
        "Master": {
          "Id": 2321,
          "Name": "三分贷 ",
          "Official_url": "http://www.baidu.com/zhixin.php?url=000000a1fNLgZFJ3FjTqfYq0aTLtozrT0G_chs0cZUBCfHO9wRltUZTUgpry8i-v0HpACuZgexqoG1E8cKZDgse7SRSoWZPymfkjG0Md68K8C8tpL_8hjbhGfJ33U0tKNitP3hb.Db_jWoH7TzqDAaFeCCQLHHr3ccSySl7-SE0GJIGHz3qis1f_UorPxD0.THdsnMKxnHfYPHbvPjD4n6KYTh7buy-b5Hm4njD0mvq1I7qzmy4o5H00TLNBTy-b5HDYPjR4PWfkrHcdnWTYPHmdrHb0ugw4TARqnHD0uy-b5H00uyw-TvPGujYs0AP_pyPogLw4TARqn6KsUWY10Zw-ThdGUh7_5H00XMfqTZn0TZ0q0A7bpyfqnWmdn1nsn1R1nWc0pgPxIv-zuyk-TLnqn0K-XZfqmyPWugP1NZ-suHGVTj_eTZuGujCkPjfdn1cdnjm1n1mknHT1njTzr1VGTduHRjCsr1VsThqbIyPYNZ-suHC1nH0zr1VYTLPGujCs0APzm1YkrHcLn6",
          "Product_description": "车辆抵押，投资有保障，放心理财，收益高上高",
          "Invest_area": "",
          "Duration_description": "",
          "Platform_est_rate": 0,
          "Platform_min_amount": 0,
          "Platform_icon_url": "http://t10.baidu.com/it/u=1680784644,2885798057&fm=58 ",
          "Risk_rank": 0
        }
      },
    ]


