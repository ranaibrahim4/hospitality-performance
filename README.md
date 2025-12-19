# Revenue Insights in the Hospitality Domain

This project contains data and analysis for hospitality revenue insights, focusing on hotel bookings, revenue generation, and performance metrics.

## 📁 Project Structure

### Dimension Tables (Star Schema)

#### `dim_date.csv`
Date dimension table containing calendar information:
- `date`: Date field
- `mmm yy`: Month and year format
- `week no`: Week number
- `day_type`: Whether the day is a weekday or weekend

#### `dim_hotels.csv`
Hotel properties dimension table:
- `property_id`: Unique identifier for each hotel property
- `property_name`: Name of the hotel property (e.g., Atliq Grands, Atliq Exotica)
- `category`: Hotel category (Luxury, Business)
- `city`: Location of the hotel (Delhi, Mumbai)

#### `dim_rooms.csv`
Room types dimension table:
- `room_id`: Room type identifier (RT1, RT2, RT3, RT4)
- `room_class`: Room classification (Standard, Elite, Premium, Presidential)

### Fact Tables

#### `fact_bookings.csv`
Detailed transaction-level booking data containing:
- `booking_id`: Unique booking identifier
- `property_id`: Foreign key to dim_hotels
- `booking_date`: Date when booking was made
- `check_in_date`: Guest check-in date
- `checkout_date`: Guest checkout date
- `no_guests`: Number of guests
- `room_category`: Room type (references dim_rooms)
- `booking_platform`: Booking channel (direct online, logtrip, tripster, others)
- `ratings_given`: Customer rating (if provided)
- `booking_status`: Status of booking (Checked Out, Cancelled, No Show)
- `revenue_generated`: Total revenue from booking
- `revenue_realized`: Actual revenue received (may differ due to cancellations)

#### `fact_aggregated_bookings.csv`
Aggregated daily booking metrics:
- `property_id`: Foreign key to dim_hotels
- `check_in_date`: Date dimension
- `room_category`: Room type
- `successful_bookings`: Number of successful bookings for the day
- `capacity`: Total room capacity available

### Additional Files

- `metrics-list.xlsx`: Excel file containing key performance indicators and metrics definitions
- `Revenue-Insights-in-the-Hospitality-Domain.pdf`: Documentation and analysis report
- `Screenshot 2025-12-19 145656.png`: Supporting screenshot/image

## 🎯 Use Cases

This dataset can be used for:
- Revenue analysis and forecasting
- Booking pattern analysis
- Performance comparison across properties and cities
- Platform performance evaluation
- Occupancy rate analysis
- Customer satisfaction analysis (via ratings)
- Cancellation and no-show analysis

## 📊 Data Model

The project follows a **star schema** data modeling approach:
- **Facts**: Transactional data (bookings, aggregated bookings)
- **Dimensions**: Descriptive attributes (date, hotels, rooms)

This structure enables efficient querying and analysis for business intelligence and reporting purposes.

## 🔗 Relationships

- `fact_bookings.property_id` → `dim_hotels.property_id`
- `fact_bookings.room_category` → `dim_rooms.room_id`
- `fact_bookings.check_in_date` → `dim_date.date`
- `fact_aggregated_bookings.property_id` → `dim_hotels.property_id`
- `fact_aggregated_bookings.room_category` → `dim_rooms.room_id`
- `fact_aggregated_bookings.check_in_date` → `dim_date.date`

## 📝 Notes

- Revenue metrics distinguish between generated and realized revenue to account for cancellations
- Booking statuses include: Checked Out, Cancelled, and No Show
- Room categories range from Standard (RT1) to Presidential (RT4)
- Data spans multiple properties across Delhi and Mumbai

