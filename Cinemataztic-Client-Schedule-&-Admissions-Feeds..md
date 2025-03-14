# **Cinema Schedule & Admissions Feeds Specification**

## **1. Overview**
This document defines the expected structure, format, and behavior of the **Schedule Feed** and **Admissions Feed** used for cinema scheduling and admissions tracking.

### **1.1 Purpose**
- The **Schedule Feed** provides information on movie showtimes, including cinema details, screen information, and movie metadata.
- The **Admissions Feed** tracks the number of admissions per show, allowing analysis of attendance trends.

### **1.2 Data Format**
Both feeds can either be in **JSON** or **XML** formats.

## **2. Schedule Feed**
The **Schedule Feed** provides information about scheduled movie screenings.

### **2.1 Fields**
| Field Name       | Type     | Description |
|-----------------|---------|------------|
| `cinema_name`   | string  | Name of the cinema. |
| `cinema_id`     | int     | Unique identifier for the cinema. |
| `screen_name`   | string  | Name of the screen or hall. |
| `screen_id`     | int     | Unique identifier for the screen/hall. |
| `show_time`     | string  | Time of the show (local timezone). |
| `movie_title`   | string  | Title of the movie being screened. |
| `original_movie_title`   | string  | Original language title of the movie being screened. |
| `poster_url`    | string  | URL to the movie poster image. |
| `genres`        | string / array | List of genres associated with the movie. |

### **2.2 Example JSON**
```json
{
  "cinema_name": "Grand Cinema",
  "cinema_id": 101,
  "screen_name": "Screen 1",
  "screen_id": 5,
  "show_time": "2025-03-15T19:30:00",
  "movie_title": "Inception",
  "original_movie_title": "Inception",
  "poster_url": "https://example.com/poster.jpg",
  "genres": ["Action", "Sci-Fi", "Thriller"]
}
```

### **2.3 Example XML**
```xml
<schedule>
  <cinema_name>Grand Cinema</cinema_name>
  <cinema_id>101</cinema_id>
  <screen_name>Screen 1</screen_name>
  <screen_id>5</screen_id>
  <show_time>2025-03-15T19:30:00</show_time>
  <movie_title>Inception</movie_title>
  <original_movie_title>Inception</movie_title>
  <poster_url>https://example.com/poster.jpg</poster_url>
  <genres>
    <genre>Action</genre>
    <genre>Sci-Fi</genre>
    <genre>Thriller</genre>
  </genres>
</schedule>
```

---

## **3. Admissions Feed**
The **Admissions Feed** provides information on the number of admissions per show.

### **3.1 Fields**
| Field Name       | Type     | Description |
|-----------------|---------|------------|
| `cinema_name`   | string  | *(Optional)* Name of the cinema. |
| `cinema_id`     | int     | Unique identifier for the cinema. |
| `screen_name`   | string  | *(Optional)* Name of the screen or hall. |
| `screen_id`     | int     | Unique identifier for the screen/hall. |
| `show_time`     | string  | Time of the show (local timezone). |
| `admissions`    | int     | Number of admissions for the show. |

### **3.2 Example JSON**
```json
{
  "cinema_id": 101,
  "screen_id": 5,
  "show_time": "2025-03-15T19:30:00",
  "admissions": 120
}
```

### **3.3 Example XML**
```xml
<admissions>
  <cinema_id>101</cinema_id>
  <screen_id>5</screen_id>
  <show_time>2025-03-15T19:30:00</show_time>
  <admissions>120</admissions>
</admissions>
```

---

## **4. Integration Guidelines**
- **Time Format**: The `show_time` field follows the **ISO 8601** standard (`YYYY-MM-DDTHH:MM:SS` in local time). We translate it internally to have timezones.
- **Data Frequency**:
  - Schedule Feed: Updated daily with upcoming showtimes. But changes can be published more frequently as desired. Preferably 10+ minutes before the show.
  - Admissions Feed: Updated in real-time or periodically based on admissions data. More than once per day.
- **API Endpoints** (some version of the following, loosely specified):
  - `GET /schedule` → Fetches the latest schedule data.
  - `GET /admissions` → Fetches admissions data.
- **Error Handling**:
  - Missing optional fields will not break the feed.
  - Use HTTP status codes (200 for success, 400 for bad requests, 500 for server errors).
- **Security Considerations**:
  - Authentication should be required to access feeds.
  - Secure API with HTTPS.

---
