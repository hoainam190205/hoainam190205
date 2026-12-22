# Hi, I’m Nguyễn Hoài Nam

I study Information Technology at UTH and build backend services with **Java, Spring Boot, Python and FastAPI**. I’m looking for a backend engineering internship.

## Selected work

### [AI Smart Parking](https://github.com/Khanggolder/AI-Smart-Parking) · Backend developer

I built the APIs that connect camera setup to parking occupancy predictions. My work included [JWT authentication and role-based access](https://github.com/Khanggolder/AI-Smart-Parking/pull/14), [parking space boundaries](https://github.com/Khanggolder/AI-Smart-Parking/pull/18) and [snapshot processing](https://github.com/Khanggolder/AI-Smart-Parking/pull/22).

When a camera image arrives, the backend sends it to the AI service, validates the predictions and stores them in PostgreSQL. I also built the [history and review APIs](https://github.com/Khanggolder/AI-Smart-Parking/pull/23) and [tested the full workflow](https://github.com/Khanggolder/AI-Smart-Parking/pull/24).

### Java backend · Team project

I worked on a Spring Boot service that syncs records created offline. I added checks to prevent duplicate records when a client retries a request and to flag conflicts for review. I also used a single database transaction to keep each status change and its history in sync.

### [Panorama Classical V2](https://github.com/hoainam190205/panorama-classical-v2) · Computer vision

I explored how to stitch photos uploaded in any order by matching visual features, finding overlapping images and blending the seams. I also built a [Streamlit app](https://github.com/hoainam190205/panorama-web-app-auto) for trying out photo stitching in a browser.

## Next project idea

I’m planning a workout and meal tracker. The idea is to suggest foods from a photo, let users correct the suggestions and confirm portion sizes, then estimate calories for the meal.
