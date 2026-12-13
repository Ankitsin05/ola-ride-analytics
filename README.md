# Ola Ride Analytics

An analysis of Ola ride bookings for July 2024, built with MySQL and Power BI. The goal was to understand why so many bookings fail, which vehicle types and payment methods drive revenue, and how drivers and customers rate their rides.

## Tools
- MySQL (views for the business questions)
- Power BI (5-page interactive dashboard)

## Dataset
Around 103K ride bookings for July 2024. Each booking has its status, vehicle type, pickup and drop location, payment method, ride distance, booking value, cancellation reasons and driver/customer ratings. The data was loaded into a MySQL table called `bookings`, and the views in this repo run on top of it.

## Dashboard
The dashboard has five pages with a date slicer and page navigation.

| Page | What it shows |
|---|---|
| Overall | Booking status breakdown and ride volume over time |
| Vehicle Type | Booking value, success value and average distance per vehicle type |
| Revenue | Revenue by payment method and daily trend |
| Cancellation | Cancellation reasons from the customer side and the driver side |
| Ratings | Driver and customer ratings per vehicle type |

### Screenshots
![Overall](Overall.png)
![Vehicle Type](Vehicle%20Type.png)
![Revenue](Revenue.png)
![Cancellations](Cancellations.png)
![Ratings](Ratings.png)

## Key findings
- Out of 103,024 bookings, 63,967 were completed and 28,933 were cancelled, a cancellation rate of 28.08%. Only about 62% of bookings ended in a ride.
- Drivers caused about 18% of all bookings to be cancelled and customers about 10%. Another 9.8% failed because no driver was found.
- When customers cancelled, the top reasons were "driver not moving" (about 30%) and "driver asked to cancel" (about 25%). Personal and car-related issues were the biggest reason on the driver side (about 35%).
- Autos average about 10 km per ride, while every other vehicle type sits close to 25 km. Booking value is spread fairly evenly across the seven vehicle types, at roughly 8M each.
- Cash and UPI make up most of the revenue by payment method.
- Average driver and customer ratings are about 4.0 across all vehicle types, so rating differences between vehicles are small.

## SQL
`ola_views.sql` contains 10 views, each answering one business question:

1. All successful bookings
2. Average ride distance per vehicle type
3. Total rides cancelled by customers
4. Top 5 customers by number of rides
5. Rides cancelled by drivers for personal and car-related issues
6. Maximum and minimum driver rating for Prime Sedan
7. All rides paid by UPI
8. Average customer rating per vehicle type
9. Total booking value of successful rides
10. Incomplete rides with the reason

`ola_queries.sql` shows how each view is queried.

## Recommendations
- Most failed bookings come from driver-side behaviour, so reducing driver cancellations (for example, penalties for repeated cancels or incentives for completing rides) would have the biggest effect on the success rate.
- Many customer cancellations happen because the driver is not moving towards the pickup. Alerting or reassigning the booking when a driver has not moved for a few minutes could save some of these rides.
- Reducing "driver not found" cases in high-demand areas and hours would recover another share of lost bookings.

## Files
- `ola power bi.pbix`: Power BI dashboard
- `ola_views.sql`: views for the 10 business questions
- `ola_queries.sql`: queries that read from the views
- PNG files: dashboard screenshots
