# 📌 관리자
### ✔️ 관리자 메인
- 고객관리 : 일반 회원 수, 기업 회원 수를 가져와 출력하고 총 합계를 구한다.  
- 오늘의 할 일 : 오늘까지 처리하지 않은 주문의 수를 가져와 출력한다. 
- 일별 매출 현황 : 총 7일의 주문, 결제, 환불 내역을 가져와 차트로 표현한다.
- 오늘 날짜를 기준으로 3일 전, 최근 7일, 30일의 매출 현황을 표로 출력한다.

### 💻 code

<details>
<summary> AdminController.java </summary>

````java
//관리자 - AdminController
@Controller
@RequestMapping("/admin/*")
@RequiredArgsConstructor
public class AdminController {
    private final AdminService adminService;
    private final ProductFileService productFileService;



    @GetMapping("/adminMain")
    public String adminMain(HttpServletRequest req){
//        세션체크
        Long adminNumber = 0L;
        if (AdminUtil.sessionCheck(req)==0L) {
            return "/admin/adminLogin";
        } else {
            adminNumber = AdminUtil.sessionCheck(req);
        }return "/admin/adminMain";
    }

}
	

````
</details>

<details>
<summary> AdminRestController.java </summary>

````java
//관리자 - AdminRestController
@RestController
@RequiredArgsConstructor
@RequestMapping("/admins/v1/*")
public class AdminRestController {
    private final AdminService adminService;
    private final ProductFileService productFileService;
    private final OrderService orderService;

//  회원 수 조회
    @GetMapping("/totalCount")
    public UserTotalVo userTotalCount(){
       return adminService.getUserTotal();
    }

//  주문 상태 수 조회
    @GetMapping("/statusCount")
    public List<OrderDto> statusCount(){
        List<OrderDto> statusCount = adminService.getStatusCount();
        return statusCount;
    }

//  7일 간 주문, 결제, 환불 내역 조회(chart)
    @GetMapping("/weeklyChart")
    public Map<String,Object> weeklyChart(){
        List<DailyOrderVo> weeklyOrder = orderService.weeklyOrder();
        List<DailyOrderVo> weeklyPayment = orderService.weeklyPayment();
        List<DailyOrderVo> weeklyRefund = orderService.weeklyRefund();
        Map<String,Object> weeklyTotal = new HashMap<>();

        weeklyTotal.put("weeklyOrder", weeklyOrder);
        weeklyTotal.put("weeklyPayment", weeklyPayment);
        weeklyTotal.put("weeklyRefund", weeklyRefund);


        return weeklyTotal;
    }

//  최근 30일 간 주문, 결제, 환불 내역 조회
    @GetMapping("/monthlyTotal")
    public Map<String,Object> monthlyTotal(){
        List<DailyOrderVo> monthlyOrder = orderService.monthlyOrder();
        List<DailyOrderVo> monthlyPayment = orderService.monthlyPayment();
        List<DailyOrderVo> monthlyRefund = orderService.monthlyRefund();
        Map<String,Object> monthlyTotal = new HashMap<>();

        monthlyTotal.put("monthlyOrder", monthlyOrder);
        monthlyTotal.put("monthlyPayment", monthlyPayment);
        monthlyTotal.put("monthlyRefund", monthlyRefund);


        return monthlyTotal;
    }

// 최근 4일 간 주문, 결제, 환불 내역 조회
    @GetMapping("/dailyOrder")
    public List<DailyOrderVo> dailyOrder(){

        List<DailyOrderVo> dailyOrders = orderService.dailyOrder();
        return dailyOrders;
    }

    @GetMapping("/dailyPayment")
    public List<DailyOrderVo> dailyPayment(){
        List<DailyOrderVo> dailyPayments = orderService.dailyPayment();
        return dailyPayments;

    }

    @GetMapping("/dailyRefund")
    public List<DailyOrderVo> dailyRefund(){
        List<DailyOrderVo> dailyRefunds = orderService.dailyRefund();
        return dailyRefunds;

    }
}
````
</details>

<details>
<summary>AdminMapper.java</summary>

```java
@Mapper
public interface AdminMapper {

//  4일 간 주문, 결제, 환불 내역
    List<DailyOrderVo> selectOrder();
    List<DailyOrderVo> selectPayment();
    List<DailyOrderVo> selectRefund();

//  7일 간 주문, 결제, 환불 내역
    List<DailyOrderVo> weeklyOrder();
    List<DailyOrderVo> weeklyPayment();
    List<DailyOrderVo> weeklyRefund();

//  30일 간 주문, 결제, 환불 내역
    List<DailyOrderVo> monthlyOrder();
    List<DailyOrderVo> monthlyPayment();
    List<DailyOrderVo> monthlyRefund();

//  주문 상태 별 수
    List<OrderDto> statusCount();

//  회원 수 
    UserTotalVo userTotalCount();
}
```
</details>

<details>
<summary>AdminService.java</summary>

```java
@Service
@RequiredArgsConstructor
@Transactional
public class AdminService {
    private final AdminMapper adminMapper;
    private final ProductFileService productFileService;

//    일반, 기업회원 조회 및 총합
    public UserTotalVo getUserTotal(){
       return adminMapper.userTotalCount();
    }

//  주문 상태 수 조회
    public List<OrderDto> getStatusCount(){
        return adminMapper.statusCount();
    }
}
```
</details>

<details>
<summary>OrderService.java</summary>

```java
package com.example.mealme.service.admin;

import com.example.mealme.mapper.AdminMapper;
import com.example.mealme.mapper.OrderMapper;
import com.example.mealme.vo.DailyOrderVo;
import lombok.RequiredArgsConstructor;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;
import java.util.Map;

@Service
@RequiredArgsConstructor
@Transactional
public class OrderService {
    private final AdminMapper adminMapper;

//  4일 간 주문, 결제, 환불 내역
    public List<DailyOrderVo> dailyOrder(){
        return adminMapper.selectOrder();
    }

    public List<DailyOrderVo> dailyPayment(){
        return adminMapper.selectPayment();
    }

    public List<DailyOrderVo> dailyRefund(){
        return adminMapper.selectRefund();
    }

//  7일 간 주문, 결제, 환불 내역
    public List<DailyOrderVo> weeklyOrder(){
        return adminMapper.weeklyOrder();
    }

    public List<DailyOrderVo> weeklyPayment(){
        return adminMapper.weeklyPayment();
    }

    public List<DailyOrderVo> weeklyRefund(){
        return adminMapper.weeklyRefund();
    }

//  30일 간 주문, 결제, 환불 내역
    public List<DailyOrderVo> monthlyOrder(){
        return adminMapper.monthlyOrder();
    }

    public List<DailyOrderVo> monthlyPayment(){
        return adminMapper.monthlyPayment();
    }

    public List<DailyOrderVo> monthlyRefund(){
        return adminMapper.monthlyRefund();
    }
}
```
</details>

<details>
<summary>AdminMapper.xml</summary>

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.example.mealme.mapper.AdminMapper">

//  회원 수 조회
    <select id="userTotalCount" resultType="userTotalVo">
        SELECT
                (SELECT COUNT(USER_NUMBER) FROM TBL_USER) AS USER_COUNT,
                (SELECT COUNT(COMPANY_NUMBER) FROM TBL_COMPANY) AS COMPANY_COUNT,
                (SELECT COUNT(USER_NUMBER) FROM TBL_USER) + (SELECT COUNT(COMPANY_NUMBER) FROM TBL_COMPANY) AS TOTAL_COUNT
        FROM DUAL

    </select>

//  주문 상태 수 조회
    <select id="statusCount" resultType="orderDto">
        SELECT ORDER_CONDITION_CODE, COUNT(ORDER_NUMBER) AS ORDER_COUNT
        FROM TBL_ORDER
        WHERE ORDER_CONDITION_CODE IN (2, 5, 3, 8, 7) AND TRUNC(sysdate) >= TRUNC(ORDER_DATE)
        GROUP BY ORDER_CONDITION_CODE
    </select>

//  4일 간 주문 내역 조회
    <select id="selectOrder" resultType="DailyOrderVo" >
        WITH date_range AS (
            SELECT TRUNC(sysdate) - LEVEL + 1 AS order_date
            FROM dual
        CONNECT BY 4 >= LEVEL
            )
        SELECT TO_CHAR(DR.order_date, 'YYYY-MM-DD') AS ORDER_DATE,
               NVL(SUM(CASE WHEN O.ORDER_NUMBER IS NOT NULL AND (O.ORDER_CONDITION_CODE = 6 OR O.ORDER_CONDITION_CODE IS NULL) THEN O.ORDER_COUNT ELSE 0 END), 0) AS TOTAL_ORDER_COUNT,
               NVL(SUM(CASE WHEN O.ORDER_NUMBER IS NOT NULL AND (O.ORDER_CONDITION_CODE = 6 OR O.ORDER_CONDITION_CODE IS NULL) THEN O.ORDER_COUNT * P.PRODUCT_PRICE ELSE 0 END), 0) AS TOTAL_PRICE,
               COUNT(CASE WHEN O.ORDER_CONDITION_CODE IS NOT NULL AND (O.ORDER_CONDITION_CODE = 6 OR O.ORDER_CONDITION_CODE IS NULL) THEN O.ORDER_CONDITION_CODE END) AS ORDER_NUMBER_COUNT
        FROM date_range DR
                 LEFT JOIN TBL_ORDER O ON TRUNC(O.ORDER_DATE) = TRUNC(DR.order_date)
                 LEFT JOIN TBL_PRODUCT P ON O.PRODUCT_NUMBER = P.PRODUCT_NUMBER
        WHERE TRUNC(DR.order_date) BETWEEN TRUNC(sysdate) - 4 AND TRUNC(sysdate)
        GROUP BY DR.order_date
        ORDER BY DR.order_date
    </select>

//  4일 간 결제 내역 조회
    <select id="selectPayment" resultType="DailyOrderVo" >
        WITH date_range AS (
            SELECT TRUNC(sysdate) - LEVEL + 1 AS order_date
            FROM dual
        CONNECT BY 4 >= LEVEL
            )
        SELECT TO_CHAR(DR.order_date, 'YYYY-MM-DD') AS ORDER_DATE,
               NVL(SUM(CASE WHEN O.ORDER_NUMBER IS NOT NULL AND (O.ORDER_CONDITION_CODE = 2 OR O.ORDER_CONDITION_CODE IS NULL) THEN O.ORDER_COUNT ELSE 0 END), 0) AS TOTAL_ORDER_COUNT,
               NVL(SUM(CASE WHEN O.ORDER_NUMBER IS NOT NULL AND (O.ORDER_CONDITION_CODE = 2 OR O.ORDER_CONDITION_CODE IS NULL) THEN O.ORDER_COUNT * P.PRODUCT_PRICE ELSE 0 END), 0) AS TOTAL_PRICE,
               COUNT(CASE WHEN O.ORDER_CONDITION_CODE IS NOT NULL AND (O.ORDER_CONDITION_CODE = 2 OR O.ORDER_CONDITION_CODE IS NULL) THEN O.ORDER_CONDITION_CODE END) AS ORDER_NUMBER_COUNT
        FROM date_range DR
                 LEFT JOIN TBL_ORDER O ON TRUNC(O.ORDER_DATE) = TRUNC(DR.order_date)
                 LEFT JOIN TBL_PRODUCT P ON O.PRODUCT_NUMBER = P.PRODUCT_NUMBER
        WHERE TRUNC(DR.order_date) BETWEEN TRUNC(sysdate) - 4 AND TRUNC(sysdate)
        GROUP BY DR.order_date
        ORDER BY DR.order_date
    </select>

//  4일 간 환불 내역 조회
    <select id="selectRefund" resultType="DailyOrderVo" >

            WITH date_range AS (
                SELECT TRUNC(sysdate) - LEVEL + 1 AS order_date
                FROM dual
        CONNECT BY 4 >= LEVEL
            )
        SELECT TO_CHAR(DR.order_date, 'YYYY-MM-DD') AS ORDER_DATE,
               NVL(SUM(CASE WHEN O.ORDER_NUMBER IS NOT NULL AND (O.ORDER_CONDITION_CODE = 11 OR O.ORDER_CONDITION_CODE IS NULL) THEN O.ORDER_COUNT ELSE 0 END), 0) AS TOTAL_ORDER_COUNT,
               NVL(SUM(CASE WHEN O.ORDER_NUMBER IS NOT NULL AND (O.ORDER_CONDITION_CODE = 11 OR O.ORDER_CONDITION_CODE IS NULL) THEN O.ORDER_COUNT * P.PRODUCT_PRICE ELSE 0 END), 0) AS TOTAL_PRICE,
               COUNT(CASE WHEN O.ORDER_CONDITION_CODE IS NOT NULL AND (O.ORDER_CONDITION_CODE = 11 OR O.ORDER_CONDITION_CODE IS NULL) THEN O.ORDER_CONDITION_CODE END) AS ORDER_NUMBER_COUNT
        FROM date_range DR
                 LEFT JOIN TBL_ORDER O ON TRUNC(O.ORDER_DATE) = TRUNC(DR.order_date)
                 LEFT JOIN TBL_PRODUCT P ON O.PRODUCT_NUMBER = P.PRODUCT_NUMBER
        WHERE TRUNC(DR.order_date) BETWEEN TRUNC(sysdate) - 4 AND TRUNC(sysdate)
        GROUP BY DR.order_date
        ORDER BY DR.order_date
    </select>

//  7일 간 주문 내역 조회
    <select id="weeklyOrder" resultType="DailyOrderVo" >
        WITH date_range AS (
            SELECT TRUNC(sysdate) - LEVEL + 1 AS order_date
            FROM dual
        CONNECT BY 7 >= LEVEL
            )
        SELECT TO_CHAR(DR.order_date, 'YYYY-MM-DD') AS ORDER_DATE,
               NVL(SUM(CASE WHEN O.ORDER_NUMBER IS NOT NULL AND (O.ORDER_CONDITION_CODE = 6 OR O.ORDER_CONDITION_CODE IS NULL) THEN O.ORDER_COUNT ELSE 0 END), 0) AS TOTAL_ORDER_COUNT,
               NVL(SUM(CASE WHEN O.ORDER_NUMBER IS NOT NULL AND (O.ORDER_CONDITION_CODE = 6 OR O.ORDER_CONDITION_CODE IS NULL) THEN O.ORDER_COUNT * P.PRODUCT_PRICE ELSE 0 END), 0) AS TOTAL_PRICE,
               COUNT(CASE WHEN O.ORDER_CONDITION_CODE IS NOT NULL AND (O.ORDER_CONDITION_CODE = 6 OR O.ORDER_CONDITION_CODE IS NULL) THEN O.ORDER_CONDITION_CODE END) AS ORDER_NUMBER_COUNT
        FROM date_range DR
                 LEFT JOIN TBL_ORDER O ON TRUNC(O.ORDER_DATE) = TRUNC(DR.order_date)
                 LEFT JOIN TBL_PRODUCT P ON O.PRODUCT_NUMBER = P.PRODUCT_NUMBER
        WHERE TRUNC(DR.order_date) BETWEEN TRUNC(sysdate) - 7 AND TRUNC(sysdate)
        GROUP BY DR.order_date
        ORDER BY DR.order_date
    </select>

//  7일 간 결제 내역 조회
    <select id="weeklyPayment" resultType="DailyOrderVo" >
        WITH date_range AS (
            SELECT TRUNC(sysdate) - LEVEL + 1 AS order_date
            FROM dual
        CONNECT BY 7 >= LEVEL
            )
        SELECT TO_CHAR(DR.order_date, 'YYYY-MM-DD') AS ORDER_DATE,
               NVL(SUM(CASE WHEN O.ORDER_NUMBER IS NOT NULL AND (O.ORDER_CONDITION_CODE = 2 OR O.ORDER_CONDITION_CODE IS NULL) THEN O.ORDER_COUNT ELSE 0 END), 0) AS TOTAL_ORDER_COUNT,
               NVL(SUM(CASE WHEN O.ORDER_NUMBER IS NOT NULL AND (O.ORDER_CONDITION_CODE = 2 OR O.ORDER_CONDITION_CODE IS NULL) THEN O.ORDER_COUNT * P.PRODUCT_PRICE ELSE 0 END), 0) AS TOTAL_PRICE,
               COUNT(CASE WHEN O.ORDER_CONDITION_CODE IS NOT NULL AND (O.ORDER_CONDITION_CODE = 2 OR O.ORDER_CONDITION_CODE IS NULL) THEN O.ORDER_CONDITION_CODE END) AS ORDER_NUMBER_COUNT
        FROM date_range DR
                 LEFT JOIN TBL_ORDER O ON TRUNC(O.ORDER_DATE) = TRUNC(DR.order_date)
                 LEFT JOIN TBL_PRODUCT P ON O.PRODUCT_NUMBER = P.PRODUCT_NUMBER
        WHERE TRUNC(DR.order_date) BETWEEN TRUNC(sysdate) - 7 AND TRUNC(sysdate)
        GROUP BY DR.order_date
        ORDER BY DR.order_date
    </select>

//  7일 간 환불 내역 조회
    <select id="weeklyRefund" resultType="DailyOrderVo" >

            WITH date_range AS (
                SELECT TRUNC(sysdate) - LEVEL + 1 AS order_date
                FROM dual
        CONNECT BY 7 >= LEVEL
            )
        SELECT TO_CHAR(DR.order_date, 'YYYY-MM-DD') AS ORDER_DATE,
               NVL(SUM(CASE WHEN O.ORDER_NUMBER IS NOT NULL AND (O.ORDER_CONDITION_CODE = 11 OR O.ORDER_CONDITION_CODE IS NULL) THEN O.ORDER_COUNT ELSE 0 END), 0) AS TOTAL_ORDER_COUNT,
               NVL(SUM(CASE WHEN O.ORDER_NUMBER IS NOT NULL AND (O.ORDER_CONDITION_CODE = 11 OR O.ORDER_CONDITION_CODE IS NULL) THEN O.ORDER_COUNT * P.PRODUCT_PRICE ELSE 0 END), 0) AS TOTAL_PRICE,
               COUNT(CASE WHEN O.ORDER_CONDITION_CODE IS NOT NULL AND (O.ORDER_CONDITION_CODE = 11 OR O.ORDER_CONDITION_CODE IS NULL) THEN O.ORDER_CONDITION_CODE END) AS ORDER_NUMBER_COUNT
        FROM date_range DR
                 LEFT JOIN TBL_ORDER O ON TRUNC(O.ORDER_DATE) = TRUNC(DR.order_date)
                 LEFT JOIN TBL_PRODUCT P ON O.PRODUCT_NUMBER = P.PRODUCT_NUMBER
        WHERE TRUNC(DR.order_date) BETWEEN TRUNC(sysdate) - 7 AND TRUNC(sysdate)
        GROUP BY DR.order_date
        ORDER BY DR.order_date
    </select>

//  30일 간 주문 내역 조회
    <select id="monthlyOrder" resultType="DailyOrderVo" >

        WITH date_range AS (
            SELECT TRUNC(sysdate) - LEVEL + 1 AS order_date
            FROM dual
        CONNECT BY 30 >= LEVEL
            )
        SELECT TO_CHAR(DR.order_date, 'YYYY-MM-DD') AS ORDER_DATE,
               NVL(SUM(CASE WHEN O.ORDER_NUMBER IS NOT NULL AND (O.ORDER_CONDITION_CODE = 6 OR O.ORDER_CONDITION_CODE IS NULL) THEN O.ORDER_COUNT ELSE 0 END), 0) AS TOTAL_ORDER_COUNT,
               NVL(SUM(CASE WHEN O.ORDER_NUMBER IS NOT NULL AND (O.ORDER_CONDITION_CODE = 6 OR O.ORDER_CONDITION_CODE IS NULL) THEN O.ORDER_COUNT * P.PRODUCT_PRICE ELSE 0 END), 0) AS TOTAL_PRICE,
               COUNT(CASE WHEN O.ORDER_CONDITION_CODE IS NOT NULL AND (O.ORDER_CONDITION_CODE = 6 OR O.ORDER_CONDITION_CODE IS NULL) THEN O.ORDER_CONDITION_CODE END) AS ORDER_NUMBER_COUNT
        FROM date_range DR
                 LEFT JOIN TBL_ORDER O ON TRUNC(O.ORDER_DATE) = TRUNC(DR.order_date)
                 LEFT JOIN TBL_PRODUCT P ON O.PRODUCT_NUMBER = P.PRODUCT_NUMBER
        WHERE TRUNC(DR.order_date) BETWEEN TRUNC(sysdate) - 30 AND TRUNC(sysdate)
        GROUP BY DR.order_date
        ORDER BY DR.order_date
    </select>

//  30일 간 결제 내역 조회
    <select id="monthlyPayment" resultType="DailyOrderVo" >

        WITH date_range AS (
            SELECT TRUNC(sysdate) - LEVEL + 1 AS order_date
            FROM dual
        CONNECT BY 30 >= LEVEL
            )
        SELECT TO_CHAR(DR.order_date, 'YYYY-MM-DD') AS ORDER_DATE,
               NVL(SUM(CASE WHEN O.ORDER_NUMBER IS NOT NULL AND (O.ORDER_CONDITION_CODE = 2 OR O.ORDER_CONDITION_CODE IS NULL) THEN O.ORDER_COUNT ELSE 0 END), 0) AS TOTAL_ORDER_COUNT,
               NVL(SUM(CASE WHEN O.ORDER_NUMBER IS NOT NULL AND (O.ORDER_CONDITION_CODE = 2 OR O.ORDER_CONDITION_CODE IS NULL) THEN O.ORDER_COUNT * P.PRODUCT_PRICE ELSE 0 END), 0) AS TOTAL_PRICE,
               COUNT(CASE WHEN O.ORDER_CONDITION_CODE IS NOT NULL AND (O.ORDER_CONDITION_CODE = 2 OR O.ORDER_CONDITION_CODE IS NULL) THEN O.ORDER_CONDITION_CODE END) AS ORDER_NUMBER_COUNT
        FROM date_range DR
                 LEFT JOIN TBL_ORDER O ON TRUNC(O.ORDER_DATE) = TRUNC(DR.order_date)
                 LEFT JOIN TBL_PRODUCT P ON O.PRODUCT_NUMBER = P.PRODUCT_NUMBER
        WHERE TRUNC(DR.order_date) BETWEEN TRUNC(sysdate) - 30 AND TRUNC(sysdate)
        GROUP BY DR.order_date
        ORDER BY DR.order_date
    </select>

//  30일 간 환불 내역 조회
    <select id="monthlyRefund" resultType="DailyOrderVo" >

        WITH date_range AS (
            SELECT TRUNC(sysdate) - LEVEL + 1 AS order_date
            FROM dual
        CONNECT BY 30 >= LEVEL
            )
        SELECT TO_CHAR(DR.order_date, 'YYYY-MM-DD') AS ORDER_DATE,
               NVL(SUM(CASE WHEN O.ORDER_NUMBER IS NOT NULL AND (O.ORDER_CONDITION_CODE = 11 OR O.ORDER_CONDITION_CODE IS NULL) THEN O.ORDER_COUNT ELSE 0 END), 0) AS TOTAL_ORDER_COUNT,
               NVL(SUM(CASE WHEN O.ORDER_NUMBER IS NOT NULL AND (O.ORDER_CONDITION_CODE = 11 OR O.ORDER_CONDITION_CODE IS NULL) THEN O.ORDER_COUNT * P.PRODUCT_PRICE ELSE 0 END), 0) AS TOTAL_PRICE,
               COUNT(CASE WHEN O.ORDER_CONDITION_CODE IS NOT NULL AND (O.ORDER_CONDITION_CODE = 11 OR O.ORDER_CONDITION_CODE IS NULL) THEN O.ORDER_CONDITION_CODE END) AS ORDER_NUMBER_COUNT
        FROM date_range DR
                 LEFT JOIN TBL_ORDER O ON TRUNC(O.ORDER_DATE) = TRUNC(DR.order_date)
                 LEFT JOIN TBL_PRODUCT P ON O.PRODUCT_NUMBER = P.PRODUCT_NUMBER
        WHERE TRUNC(DR.order_date) BETWEEN TRUNC(sysdate) - 30 AND TRUNC(sysdate)
        GROUP BY DR.order_date
        ORDER BY DR.order_date
    </select>
</mapper>

```
</details>

<details>
<summary>admin.js</summary>

```javascript
import * as daily from '../module/daily.js';

daily.getDailyOrder(chartDate,dailyOrder,showError);

chartDate();

// 날짜 형식 변환
function chartDate() {
  let today = new Date();
  let todayDates = [];
  for(let i = 0; i < 4; i++){
    let date = new Date(today);

    date.setDate(date.getDate()-i);

    let month = String(date.getMonth()+1).padStart(2,'0');
    let day = String(date.getDate()).padStart(2,'0');

    let formattedDate = month + '월' + day + '일';
    todayDates.push(formattedDate);
    console.log(formattedDate);

  }

  console.log(todayDates);

// 차트
  let dayOfWeek = today.getDay();
  let weekdays = ["일요일", "월요일", "화요일", "수요일", "목요일", "금요일", "토요일"];
  let todayIs = weekdays[dayOfWeek];
  document.getElementById("weekDay").textContent = todayIs;
  $('#dailyCountTitle1').text(todayDates[3]);
  $('#dailyCountTitle2').text(todayDates[2]);
  $('#dailyCountTitle3').text(todayDates[1]);
  $('.dailyCountTitleToday').text(todayDates[0]);
  $('.todayDayIs').text(todayDates[0]);

}


// 주문
function dailyOrder(order) {
  console.log(order);
  $('.dailyCountOrderPrice1').text(order[0].totalPrice);
  $('.dailyCountOrderPrice2').text(order[1].totalPrice);
  $('.dailyCountOrderPrice3').text(order[2].totalPrice);
  $('.dailyCountOrderPrice4').text(order[3].totalPrice);
 console.log(order[3].totalOrderCount);

  $('.dailyCountOrderCount1').text(order[0].orderNumberCount);
  $('.dailyCountOrderCount2').text(order[1].orderNumberCount);
  $('.dailyCountOrderCount3').text(order[2].orderNumberCount);
  $('.dailyCountOrderCount4').text(order[3].orderNumberCount);


}

daily.getDailyOrder(chartDate,dailyOrder,showError);

//주간 주문,결제,환불
function weeklyTotal(order){
  let avgPrice = (order.weeklyOrder[0].totalPrice + order.weeklyOrder[1].totalPrice + order.weeklyOrder[2].totalPrice + order.weeklyOrder[3].totalPrice + order.weeklyOrder[4].totalPrice + order.weeklyOrder[5].totalPrice + order.weeklyOrder[6].totalPrice)/7;
  $('.weeklyCountOrderPriceAvg').text(Math.round(avgPrice));
  let avgCount = (order.weeklyOrder[0].orderNumberCount + order.weeklyOrder[1].orderNumberCount + order.weeklyOrder[2].orderNumberCount + order.weeklyOrder[3].orderNumberCount + order.weeklyOrder[4].orderNumberCount + order.weeklyOrder[5].orderNumberCount + order.weeklyOrder[6].orderNumberCount)/7;
  $('.weeklyCountOrderCountAvg').text(Math.round(avgCount));

  let avgPrice2 = (order.weeklyPayment[0].totalPrice + order.weeklyPayment[1].totalPrice + order.weeklyPayment[2].totalPrice + order.weeklyPayment[3].totalPrice + order.weeklyPayment[4].totalPrice + order.weeklyPayment[5].totalPrice + order.weeklyPayment[6].totalPrice)/7;
  $('.weeklyCountPayedPriceAvg').text(Math.round(avgPrice2));
  let avgCount2 = (order.weeklyPayment[0].orderNumberCount + order.weeklyPayment[1].orderNumberCount + order.weeklyPayment[2].orderNumberCount + order.weeklyPayment[3].orderNumberCount + order.weeklyPayment[4].orderNumberCount + order.weeklyPayment[5].orderNumberCount + order.weeklyPayment[6].orderNumberCount)/7;
  $('.weeklyCountPayedCountAvg').text(Math.round(avgCount2));

  let avgPrice3 = (order.weeklyRefund[0].totalPrice + order.weeklyRefund[1].totalPrice + order.weeklyRefund[2].totalPrice + order.weeklyRefund[3].totalPrice + order.weeklyRefund[4].totalPrice + order.weeklyRefund[5].totalPrice + order.weeklyRefund[6].totalPrice)/7;
  $('.weeklyCountRefundPriceAvg').text(Math.round(avgPrice3));
  let avgCount3 = (order.weeklyRefund[0].orderNumberCount + order.weeklyRefund[1].orderNumberCount + order.weeklyRefund[2].orderNumberCount + order.weeklyRefund[3].orderNumberCount + order.weeklyRefund[4].orderNumberCount + order.weeklyRefund[5].orderNumberCount + order.weeklyRefund[6].orderNumberCount)/7;
  $('.weeklyCountRefundCountAvg').text(Math.round(avgCount3));

  let totalPrice = order.weeklyOrder[0].totalPrice + order.weeklyOrder[1].totalPrice + order.weeklyOrder[2].totalPrice + order.weeklyOrder[3].totalPrice + order.weeklyOrder[4].totalPrice + order.weeklyOrder[5].totalPrice + order.weeklyOrder[6].totalPrice;
  let totalCount = order.weeklyOrder[0].orderNumberCount + order.weeklyOrder[1].orderNumberCount + order.weeklyOrder[2].orderNumberCount + order.weeklyOrder[3].orderNumberCount + order.weeklyOrder[4].orderNumberCount + order.weeklyOrder[5].orderNumberCount + order.weeklyOrder[6].orderNumberCount;
  $('.weeklyCountOrderPriceTotal').text(totalPrice);
  $('.weeklyCountOrderCountTotal').text(totalCount);

  let totalPrice2 = order.weeklyPayment[0].totalPrice + order.weeklyPayment[1].totalPrice + order.weeklyPayment[2].totalPrice + order.weeklyPayment[3].totalPrice + order.weeklyPayment[4].totalPrice + order.weeklyPayment[5].totalPrice + order.weeklyPayment[6].totalPrice;
  let totalCount2 = order.weeklyPayment[0].orderNumberCount + order.weeklyPayment[1].orderNumberCount + order.weeklyPayment[2].orderNumberCount + order.weeklyPayment[3].orderNumberCount + order.weeklyPayment[4].orderNumberCount + order.weeklyPayment[5].orderNumberCount + order.weeklyPayment[6].orderNumberCount;
  $('.weeklyCountPayedPriceTotal').text(totalPrice2);
  $('.weeklyCountPayedCountTotal').text(totalCount2);

  let totalPrice3 = order.weeklyRefund[0].totalPrice + order.weeklyRefund[1].totalPrice + order.weeklyRefund[2].totalPrice + order.weeklyRefund[3].totalPrice + order.weeklyRefund[4].totalPrice + order.weeklyRefund[5].totalPrice + order.weeklyRefund[6].totalPrice;
  let totalCount3 = order.weeklyRefund[0].orderNumberCount + order.weeklyRefund[1].orderNumberCount + order.weeklyRefund[2].orderNumberCount + order.weeklyRefund[3].orderNumberCount + order.weeklyRefund[4].orderNumberCount + order.weeklyRefund[5].orderNumberCount + order.weeklyRefund[6].orderNumberCount;
  $('.weeklyCountRefundPriceTotal').text(totalPrice3);
  $('.weeklyCountRefundCountTotal').text(totalCount3);
}

daily.getWeeklyTotal(weeklyTotal,showError);


//월간 주문,결제,환불
function monthlyTotal(order){
  let sum = 0;
  let sum2 = 0;
  let sum3 = 0;
  let sum4 = 0;
  let sum5 = 0;
  let sum6 = 0;
  for (let i = 0; i < 30; i++) {
    sum += order.monthlyOrder[i].totalPrice;
    sum2 += order.monthlyOrder[i].orderNumberCount;
    sum3 += order.monthlyPayment[i].totalPrice;
    sum4 += order.monthlyPayment[i].orderNumberCount;
    sum5 += order.monthlyRefund[i].totalPrice;
    sum6 += order.monthlyRefund[i].orderNumberCount;
  }
  console.log(sum);
  let avgPrice = sum/30;
  $('.monthlyCountOrderPriceAvg').text(Math.round(avgPrice));
  let avgCount = sum2/30;
  $('.monthlyCountOrderCountAvg').text(Math.round(avgCount));

  let avgPrice2 = sum3/30;
  $('.monthlyCountPayedPriceAvg').text(Math.round(avgPrice2));
  let avgCount2 = sum4/30;
  $('.monthlyCountPayedCountAvg').text(Math.round(avgCount2));

  let avgPrice3 = sum5/30;
  $('.monthlyCountRefundPriceAvg').text(Math.round(avgPrice3));
  let avgCount3 = sum6/30;
  $('.monthlyCountRefundCountAvg').text(Math.round(avgCount3));

  let totalPrice = sum;
  let totalCount = sum2;
  $('.monthlyCountOrderPriceTotal').text(totalPrice);
  $('.monthlyCountOrderCountTotal').text(totalCount);

  let totalPrice2 = sum3;
  let totalCount2 = sum4;
  $('.monthlyCountPayedPriceTotal').text(totalPrice2);
  $('.monthlyCountPayedCountTotal').text(totalCount2);

  let totalPrice3 = sum5;
  let totalCount3 = sum6;
  $('.monthlyCountRefundPriceTotal').text(totalPrice3);
  $('.monthlyCountRefundCountTotal').text(totalCount3);
}

daily.getMonthlyTotal(monthlyTotal,showError);

//결제
function dailyPayment(order) {
  console.log(order);
  $('.dailyCountPayedPrice1').text(order[0].totalPrice);
  $('.dailyCountPayedPrice2').text(order[1].totalPrice);
  $('.dailyCountPayedPrice3').text(order[2].totalPrice);
  $('.dailyCountPayedPrice4').text(order[3].totalPrice);


  $('.dailyCountPayedCount1').text(order[0].orderNumberCount);
  $('.dailyCountPayedCount2').text(order[1].orderNumberCount);
  $('.dailyCountPayedCount3').text(order[2].orderNumberCount);
  $('.dailyCountPayedCount4').text(order[3].orderNumberCount);



}

daily.getDailyPayment(chartDate,dailyPayment,showError);

//환불

function dailyRefund(order) {
  console.log(order);
  $('.dailyCountRefundPrice1').text(order[0].totalPrice);
  $('.dailyCountRefundPrice2').text(order[1].totalPrice);
  $('.dailyCountRefundPrice3').text(order[2].totalPrice);
  $('.dailyCountRefundPrice4').text(order[3].totalPrice);


  $('.dailyCountRefundCount1').text(order[0].orderNumberCount);
  $('.dailyCountRefundCount2').text(order[1].orderNumberCount);
  $('.dailyCountRefundCount3').text(order[2].orderNumberCount);
  $('.dailyCountRefundCount4').text(order[3].orderNumberCount);


}

daily.getDailyRefund(chartDate,dailyRefund,showError);

// 상태에 따른 개수 뽑기
function statusCount(status){
console.log(status)
  status.forEach((item) => {
    const orderConditionCode = item.orderConditionCode;
    const orderCount = item.orderCount;
    const spanElement = $(`.status input[value="${orderConditionCode}"]`).parent();
    spanElement.text(orderCount);

  })
}
daily.getStatusCount(statusCount,showError);

//일반,기업 회원 조회 및 총합
function userTotal(user){
  console.log(user)
  $('#n-user').text(user.userCount);
  $('#c-user').text(user.companyCount);
  $('#user-total').text(user.totalCount);

}
daily.getUserTotal(userTotal,showError);


//차트
daily.getWeeklyChart(weeklyChart,showError);
function weeklyChart(order) {
  console.log(order);
  let today = new Date();
  let todayDates = [];
  for (let i = 0; i < 7; i++) {
    let date = new Date(today);
    date.setDate(date.getDate() - i);

    let year = date.getFullYear();
    let month = String(date.getMonth() + 1).padStart(2, '0');
    let day = String(date.getDate()).padStart(2, '0');

    let formattedDate = month + '월' + day + '일';
    todayDates.push(formattedDate);
  }
  var ctx = document.getElementById('myChart');

  var data = {

    labels: [todayDates[6], todayDates[5], todayDates[4], todayDates[3], todayDates[2], todayDates[1], todayDates[0]],
    datasets: [
      {
        label: '주문',
        data: [order.weeklyOrder[0].totalPrice, order.weeklyOrder[1].totalPrice, order.weeklyOrder[2].totalPrice, order.weeklyOrder[3].totalPrice, order.weeklyOrder[4].totalPrice, order.weeklyOrder[5].totalPrice, order.weeklyOrder[6].totalPrice],
        borderColor: 'rgba(32, 178, 170, 0.7)',
        backgroundColor: 'transparent',
      },
      {
        label: '결제',
        data: [order.weeklyPayment[0].totalPrice, order.weeklyPayment[1].totalPrice, order.weeklyPayment[2].totalPrice, order.weeklyPayment[3].totalPrice, order.weeklyPayment[4].totalPrice, order.weeklyPayment[5].totalPrice, order.weeklyPayment[6].totalPrice],
        borderColor: 'rgba(255, 26, 104, 0.7)',
        backgroundColor: 'transparent',
      },
      {
        label: '환불',
        data: [order.weeklyRefund[0].totalPrice, order.weeklyRefund[1].totalPrice, order.weeklyRefund[2].totalPrice, order.weeklyRefund[3].totalPrice, order.weeklyRefund[4].totalPrice, order.weeklyRefund[5].totalPrice, order.weeklyRefund[6].totalPrice],
        borderColor: 'rgba(255, 206, 86, 0.7)',
        backgroundColor: 'transparent',
      }
      // Add more datasets if needed
    ],
  };

  new Chart(ctx, {
    type: 'line',
    data: data,
    options: {
      responsive: true,
      plugins: {
        legend: {
          position: 'top',
        },
        title: {
          display: true

        },
      },
      scales:{
        x:{
          ticks:{
            font:{
              size: 10,
            }
          }
        }
      }
    },

  });
}

function showError(a, b, c){
  console.log(c);
}
```
</details>

<details>
<summary>daily.js</summary>

```javascript
/**
 * admin.js와 연결된 module입니다.
 * @param callback chartDate 함수를 가져옵니다. order객체를 통해 날짜 정보를 가져옵니다.
 * @param callbackOrder dailyOrder 함수를 가져옵니다. order객체를 통해
 *                      주문 내역과 관련된 totalPrice, orderNumberCount를 가져옵니다.
 * @param error
 */
export function getDailyOrder(callback,callbackOrder,error){
    $.ajax({
        url : `/admins/v1/dailyOrder`,
        type : 'get',
        dataType : 'json',
        success : function (order){
            if(callback){
                callback(order);
                callbackOrder(order);

            }
        },
        error : error
    });
}

/**
 *
 * @param callback chartDate 함수를 가져옵니다. order객체를 통해 날짜 정보를 가져옵니다.
 * @param callbackOrder dailyPayment 함수를 가져옵니다. order객체를 통해
 *                      결제 내역과 관련된 totalPrice, orderNumberCount를 가져옵니다.
 * @param error
 */
export function getDailyPayment(callback,callbackOrder,error){
    $.ajax({
        url : `/admins/v1/dailyPayment`,
        type : 'get',
        dataType : 'json',
        success : function (order){
            if(callback){
                callback(order);
                callbackOrder(order);
            }
        },
        error : error
    });
}

/**
 *
 * @param callback chartDate 함수를 가져옵니다. order객체를 통해 날짜 정보를 가져옵니다.
 * @param callbackOrder dailyRefund 함수를 가져옵니다. order객체를 통해
 *                      환불 내역과 관련된 totalPrice, orderNumberCount를 가져옵니다.
 * @param error
 */
export function getDailyRefund(callback,callbackOrder,error){
    $.ajax({
        url : `/admins/v1/dailyRefund`,
        type : 'get',
        dataType : 'json',
        success : function (order){
            if(callback){
                callback(order);
                callbackOrder(order);
            }
        },
        error : error
    });
}

/**
 *
 * @param callback weeklyChart 함수를 가져옵니다.
 *                 order객체를 통해 7일 간의 주문, 결제, 환불에 대한 totalPrice와
 *                 날짜 정보를 가져옵니다.
 *                 chart.js를 활용했습니다.
 * @param error
 */
export function getWeeklyChart(callback,error){
    $.ajax({
        url : `/admins/v1/weeklyChart`,
        type : 'get',
        dataType : 'json',
        success : function (order){
            if(callback){
                callback(order);
            }
        },
        error : error
    });
}

/**
 *
 * @param callback weeklyTotal 함수를 불러옵니다.
 *                 order객체를 통해 7일 간의 주문, 결제, 환불과 관련된 totalPrice와 orderNumberCount를 가져옵니다.
 *                 총 합과 평균을 구하여 출력합니다.
 * @param error
 */
export function getWeeklyTotal(callback,error){
    $.ajax({
        url : `/admins/v1/weeklyTotal`,
        type : 'get',
        dataType : 'json',
        success : function (order){
            if(callback){
                callback(order);
            }
        },
        error : error
    });
}

/**
 *
 * @param callback monthlyTotal 함수를 불러옵니다.
 *                 order객체를 통해 30일 간의 주문, 결제, 환불과 관련된 totalPrice와 orderNumberCount를 가져옵니다.
 *                 총 합과 평균을 구하여 출력합니다.
 * @param error
 */
export function getMonthlyTotal(callback,error){
    $.ajax({
        url : `/admins/v1/monthlyTotal`,
        type : 'get',
        dataType : 'json',
        success : function (order){
            if(callback){
                callback(order);
            }
        },
        error : error
    });
}

/**
 *
 * @param callback statusCount 함수를 불러옵니다.
 *                 order객체를 통해 주문 상태에 따른 orderCount를 가져옵니다.
 *                 주문 상태를 알려주는 orderConditionCode에 알맞은 orderCount가 출력됩니다.
 * @param error
 */
export function getStatusCount(callback,error){
    $.ajax({
        url : `/admins/v1/statusCount`,
        type : 'get',
        dataType : 'json',
        success : function (order){
            if(callback){
                callback(order);
            }
        },
        error : error
    });
}

/**
 *
 * @param callback userTotal 함수를 불러옵니다.
 *                 order객체를 통해 일반 회원 수인 userCount, 기업 회원 수인 companyCount,
 *                 두 회원 수를 합한 totalCount를 출력합니다.
 * @param error
 */
export function getUserTotal(callback,error){
    $.ajax({
        url : `/admins/v1/totalCount`,
        type : 'get',
        dataType : 'json',
        success : function (order){
            if(callback){
                callback(order);


            }
        },
        error : error
    });
}
```
</details>

### 📷 View
<details>
<summary>Image</summary>
</details>

***
### ✔️ 일반 회원 관리
- 회원정보 조회 : 이름, 아이디, 이메일을 검색하여 회원을 조회합니다.  
- 회원 목록 : 검색한 결과를 출력합니다. 총 회원 수와 검색 결과 건수를 보여주며,
             체크 박스를 선택한 회원을 탈퇴 시킬 수 있습니다.

### 💻 code

<details>
<summary>AdminController</summary>

```java
@Controller
@RequestMapping("/admin/*")
@RequiredArgsConstructor
public class AdminController {
    private final AdminService adminService;
    private final ProductFileService productFileService;

    @GetMapping("/userList")
    public String userList(HttpServletRequest req){
        //        세션체크
        Long adminNumber = 0L;
        if (AdminUtil.sessionCheck(req)==0L) {
            return "/admin/adminLogin";
        } else {
            adminNumber = AdminUtil.sessionCheck(req);
        }return "/admin/userList";
    }
}
```
</details>

<details>
<summary>AdminRestController</summary>

```java
@RestController
@RequiredArgsConstructor
@RequestMapping("/admins/v1/*")
public class AdminRestController {
    private final AdminService adminService;
    private final ProductFileService productFileService;
    private final OrderService orderService;

   /**
     *
     * @param page -> @PathVariable을 이용하여 URI값에 page라는 변수를 전달하여 처리하였습니다.
     * @param searchVo -> searchVo는 keyword, searchType, productType을 가지고 있으며
     *                    검색을 위해 만든 vo입니다. 
     * @return -> pageVo, userList(회원목록), userTotal(총 회원 수), searchTotal(검색 결과에 따른 회원 수)를
     *            findUser 객체에 넣어 return합니다.
     */
    @GetMapping("/searchUserList/{page}")
    public Map<String, Object> findUserList(@PathVariable("page") int page, SearchVo searchVo) {
        Criteria criteria = new Criteria(page, 10);

        PageVo pageVo = new PageVo(criteria, adminService.getTotal(searchVo));
        List<UserDto> searchUser = adminService.searchUserList(searchVo, criteria);
        int userTotal = adminService.userTotal();
        int searchTotal = adminService.getTotal(searchVo);

        Map<String, Object> findUser = new HashMap<>();
        findUser.put("pageVo", pageVo);
        findUser.put("userList", searchUser);
        findUser.put("userTotal", userTotal);
        findUser.put("searchTotal", searchTotal);
        return findUser;
    }

     /**
     *
     * @param checkBoxArr -> RequestBody를 통해 JSON형태의 데이터를 checkBoxArr이라는 JAVA객체에 넣었습니다.
     * @return -> checkBoxArr은 선택된 체크박스에 해당하는 userNumber을 가지고 있는 객체입니다.
     *            한번에 여러 개를 선택할 수 있으며 배열 형태로 가져옵니다.
     *            가져온 userNumber을 조회하여 회원탈퇴를 진행하는 과정입니다.
     */
    @PostMapping(value = "/deleteUserList")
    public Map<String, List<String>> deleteUserList(@RequestBody Map<String, List<String>> checkBoxArr) {
        System.out.println("=============================================================");
        System.out.println(checkBoxArr);
        List<String> numberList = checkBoxArr.get("checkBoxArr");

        String checkNum = "";
        for (String str : numberList) {
            checkNum = str;
            adminService.deleteUserList(Collections.singletonList(checkNum));
        }
        return checkBoxArr;
    }
}
```
</details>

<details>
<summary>AdminMapper.java</summary>

```java
@Mapper
public interface AdminMapper {
//  전체 회원 조회
    List<UserDto> selectAll();

//  검색 회원 조회
    List<UserDto> searchUser(@Param("searchVo") SearchVo searchVo , @Param("criteria") Criteria criteria);

//  회원 삭제
    Long delete(String userNumber);

//  검색 결과에 따른 회원 수 조회
    public int selectTotal(@Param("searchVo")SearchVo searchVo);

//  전체 회원 수
    int userTotal();

}
```
</details>

<details>
<summary>AdminService</summary>

```java
@Service
@RequiredArgsConstructor
@Transactional
public class AdminService {
    private final AdminMapper adminMapper;
    private final ProductFileService productFileService;

//  검색 회원 조회
    public List<UserDto> searchUserList(SearchVo searchVo, Criteria criteria){
        return adminMapper.searchUser(searchVo, criteria);
    }

//  유저 삭제

    /**
     * 
     * @param checkBoxArr -> 선택된 체크박스를 배열 형태로 담은 객체입니다. 
     *                       체크박스마다 userNumber을 가지고 있으며 이를 조회하여
     *                       회원정보를 삭제하는 서비스입니다.   
     */
    public void deleteUserList(List<String> checkBoxArr){
        if(checkBoxArr == null){
            throw new IllegalArgumentException("회원을 선택하세요.");
        }

        for(int i=0; i<checkBoxArr.size(); i++){
            adminMapper.delete(checkBoxArr.get(i));
        }
    }
}
```
</details>

<details>
<summary>AdminMapper.xml</summary>

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.example.mealme.mapper.AdminMapper">

//  검색한 회원 조회
    <select id="searchUser" resultType="userDto">
        SELECT USER_NUMBER, USER_NAME, USER_BIRTH, USER_ID, USER_GENDER, USER_PHONE_NUMBER, USER_ADDRESS1, USER_EMAIL,
        TO_CHAR(USER_JOIN_DATE, 'yyyy-mm-dd') USER_JOIN_DATE
        FROM( SELECT ROWNUM AS RNUM, USER_NUMBER, USER_NAME, USER_BIRTH, USER_ID, USER_GENDER, USER_PHONE_NUMBER,
        USER_ADDRESS1, USER_EMAIL, USER_JOIN_DATE
        FROM( SELECT USER_NUMBER, USER_NAME, USER_BIRTH, USER_ID, USER_GENDER, USER_PHONE_NUMBER, USER_ADDRESS1,
        USER_EMAIL, USER_JOIN_DATE
        FROM TBL_USER where 1 = 1
        <if test="!searchVo.keyword.equals('')">
            <if test="searchVo.searchType.equals('name')">and USER_NAME like '%'|| #{searchVo.keyword}|| '%'
            </if>
            <if test="searchVo.searchType.equals('id')">
                and USER_ID like '%'|| #{searchVo.keyword}|| '%'
            </if>
            <if test="searchVo.searchType.equals('email')">
                and USER_EMAIL like '%'|| #{searchVo.keyword}|| '%'
            </if>
        </if>
        )S1
        <![CDATA[
              WHERE ROWNUM <= #{criteria.page} * #{criteria.amount}
            ]]>

        )S2
        WHERE RNUM > (#{criteria.page} - 1) * #{criteria.amount}

    </select>

//  회원 탈퇴
    <delete id="delete">
        DELETE
        FROM TBL_USER
        WHERE USER_NUMBER = #{userNumber}

    </delete>

//  총 회원 수 조회
    <select id="userTotal" resultType="_int">
        SELECT COUNT(USER_NUMBER) FROM TBL_USER
    </select>

//  검색 결과로 나온 회원 수 조회
    <select id="selectTotal" resultType="_int">
        SELECT COUNT(USER_NUMBER) FROM TBL_USER
        <where>
            <if test="!searchVo.keyword.equals('')">
                <if test="searchVo.searchType.equals('name')">
                    USER_NAME like '%'|| #{searchVo.keyword}|| '%'
                </if>
                <if test="searchVo.searchType.equals('id')">
                    USER_ID like '%'|| #{searchVo.keyword}|| '%'
                </if>
                <if test="searchVo.searchType.equals('email')">
                    USER_EMAIL like '%'|| #{searchVo.keyword}|| '%'
                </if>
            </if>
        </where>
    </select>
</mapper>
```
</details>
