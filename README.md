# JNE-Dimensional-Modeling
Data warehouse dimensional modeling for logistic company in BigQuery.

## Overview
This repository contains Entity Relationship Diagram (ERD) schema for the JNE (Jalur Nugraha Ekakurir) logistics system, covering the entire delivery process, from the moment a customer places an order to the moment the package is delivered by the courier. This ERD is designed to support data-driven analytics and reporting.

## ERD Structure
### Fact Table
| name | description |
| --- | --- |
| shipment | stores key shipment transaction information, including weight, volume, cost, time, location, and courier. |
### Dimension Table
| name | description |
| --- | --- |
| customer | customer information such as region, customer type, and transaction history. |
| courier | courier details, vehicle, and active status. |
| vehicle | details of the vehicle used by the courier. |
| location | location information (pickup/drop-off), linked to city and district. |
| city and district | geographical hierarchy of locations. |
|service | logistics service type, SLA, weight/volume limits. |
| product | type of logistics service product. |
| region | customer region. |
| type | customer category. |

## Data Warehouse Schema
For large enterprises, the appropriate data schema type is Snowflake Schema.

![Group 6](https://github.com/user-attachments/assets/d86b319d-59b2-49ab-b024-9dd36f314165)

## Business Use Cases
This ERD is designed to answer various important business questions in logistics, such as:  
• Courier and vehicle performance.  
• Service effectiveness (SLA, delays).  
• Customer segmentation based on region and type.  
• Cost analysis and delivery profitability.  
• Delivery distribution based on geographical location.

## Analytical Query Examples
### 1. Delivery Delay Percentage per Service
<pre>
SELECT
  s.service_code,
  sv.service_name,
  COUNTIF(s.is_late) AS late_deliveries,
  COUNT(*) AS total_shipments,
  ROUND(COUNTIF(s.is_late) / COUNT(*) * 100, 2) AS late_percentage
FROM
  shipment s
JOIN
  service sv ON s.service_code = sv.service_code
GROUP BY
  s.service_code, sv.service_name
ORDER BY
  late_percentage DESC;
</pre>
### 2. Courier Performance Based on Average Rating
<pre>
SELECT
  c.courier_id,
  c.phone_number,
  v.vehicle_name,
  ROUND(AVG(s.rating_score), 2) AS avg_rating,
  COUNT(s.tracking_number) AS total_deliveries
FROM
  shipment s
JOIN
  courier c ON s.courier_id = c.courier_id
JOIN
  vehicle v ON c.vehicle_id = v.vehicle_id
GROUP BY
  c.courier_id, c.phone_number, v.vehicle_name
ORDER BY
  avg_rating DESC
LIMIT 10;
</pre>
### 3. Number of Shipments per City and District
<pre>
SELECT
  ct.city_name,
  d.district_name,
  COUNT(s.tracking_number) AS total_shipments
FROM
  shipment s
JOIN
  location l ON s.dropoff_location_id = l.location_id
JOIN
  district d ON l.district_code = d.district_code
JOIN
  city ct ON l.city_code = ct.city_code
GROUP BY
  ct.city_name, d.district_name
ORDER BY
  total_shipments DESC;
</pre>
### 4. Average Shipping Costs by Region and Customer Type
<pre>
SELECT
  r.region_name,
  t.customer_type,
  ROUND(AVG(s.shipment_cost), 2) AS avg_cost
FROM
  shipment s
JOIN
  customer c ON s.customer_id = c.customer_id
JOIN
  region r ON c.region_code = r.region_code
JOIN
  type t ON c.type_id = t.type_id
GROUP BY
  r.region_name, t.customer_type
ORDER BY
  avg_cost DESC;
</pre>
### 5. Total Shipments and Average Weight per Service Type
<pre>
SELECT
  sv.service_name,
  COUNT(s.tracking_number) AS total_shipments,
  ROUND(AVG(s.package_weight), 2) AS avg_weight
FROM
  shipment s
JOIN
  service sv ON s.service_code = sv.service_code
GROUP BY
  sv.service_name
ORDER BY
  total_shipments DESC;
</pre>
