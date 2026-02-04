1. 20,332,093

2. SELECT COUNT(DISTINCT PULocationID) FROM `ny_taxi.external_yellow_tripdata`

SELECT COUNT(DISTINCT PULocationID) FROM `ny_taxi.yellow_tripdata_non_partitioned`

0 and 155.12

3. SELECT PULocationID FROM `ny_taxi.yellow_tripdata_non_partitioned`

SELECT PULocationID, DOLocationID FROM `ny_taxi.yellow_tripdata_non_partitioned`

4. SELECT COUNT(fare_amount) FROM `ny_taxi.yellow_tripdata_non_partitioned` where fare_amount = 0

8333

5. CREATE OR REPLACE TABLE ny_taxi.yellow_tripdata_partitioned_clustered
PARTITION BY DATE(tpep_dropoff_datetime)
CLUSTER BY VendorID AS
SELECT * FROM ny_taxi.external_yellow_tripdata;

6.SELECT DISTINCT(VendorID) from `ny_taxi.yellow_tripdata_non_partitioned` where DATE(tpep_dropoff_datetime) BETWEEN '2024-03-01' AND '2024-03-15'

SELECT DISTINCT(VendorID) from `ny_taxi.yellow_tripdata_partitioned_clustered` where DATE(tpep_dropoff_datetime) BETWEEN '2024-03-01' AND '2024-03-15'

310.24 MB and 26.84 MB
