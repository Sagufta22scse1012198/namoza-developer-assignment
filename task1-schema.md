# Task 1 – GTM Event Schema

## Step 1: Understand the Website

I started by reading the assignment carefully to understand the OrthoNow website and identify the important user interactions. This helped me decide which actions should be tracked using Google Tag Manager (GTM) and Google Analytics 4 (GA4).

### User Interactions
- Appointment Booking Form (3 Steps)
- Call Now Button
- WhatsApp Chat
- Download Patient Guide
- Clinic Location Page View
- Blog Article Scroll
## Step 2: GTM Event Schema

| Event Name | Trigger Type | Key Parameters | GA4 Report / Audience |
|------------|-------------|---------------|-----------------------|
| booking_step_complete | Custom Event | step_number, clinic_location, specialty | Funnel Exploration |
| booking_completed | Form Submit | booking_id, clinic_location, specialty | Conversions |
| call_now_click | Click | phone_number, page_name, clinic_location | Engagement Report |
| whatsapp_click | Click | page_name, clinic_location, device_type | User Engagement |
| patient_guide_download | Form Submit | patient_name, phone_number, guide_name | Lead Generation |
| clinic_page_view | Page View | clinic_name, city, page_url | Pages and Screens |
| blog_scroll_90 | Scroll (90%) | article_title, scroll_percentage, page_url | Content Engagement |
## Step 3: dataLayer Push for the Booking Form
window.dataLayer = window.dataLayer || [];

window.dataLayer.push({
  event: "booking_step_complete",
  step_number: 1,
  step_name: "location_specialty_selected",
  clinic_location: "Bengaluru",
  specialty: "Orthopaedics"
});
window.dataLayer.push({
  event: "booking_step_complete",
  step_number: 2,
  step_name: "patient_details_entered",
  patient_name: "John Doe",
  phone_number: "9876543210",
  preferred_date: "2026-07-10"
});
window.dataLayer.push({
  event: "booking_completed",
  step_number: 3,
  step_name: "booking_confirmed",
  clinic_location: "Bengaluru",
  booking_status: "Confirmed",
  appointment_type: "Consultation"
});
## Step 4: Funnel Drop-off Tracking

The booking form has three steps. Each step sends a separate `booking_step_complete` event to the dataLayer. Google Tag Manager (GTM) listens for these events and forwards them to Google Analytics 4 (GA4).

### Tracking Details

| Booking Step | GTM Trigger | Event Sent |
|--------------|-------------|------------|
| Step 1 – Clinic & Specialty Selected | Custom Event | booking_step_complete |
| Step 2 – Patient Details Entered | Custom Event | booking_step_complete |
| Step 3 – Booking Confirmed | Custom Event | booking_completed |

### How Funnel Drop-off is Measured

In GA4 Funnel Exploration, I would create a funnel using these three events. This allows us to see how many users complete each step and where they leave the booking process.

For example:
- Users who complete Step 1 but not Step 2 are counted as a drop-off after Step 1.
- Users who complete Step 2 but not Step 3 are counted as a drop-off after Step 2.
- Users who complete all three steps are counted as successful bookings.

This analysis helps identify where users face difficulties so the booking process can be improved.
## Step 5: Google Ads Conversion Action

### Selected Conversion Event

**Event Name:** `booking_completed`

### Why I Selected This Event

I would import the **booking_completed** event into Google Ads because it represents a successful appointment booking. Unlike button clicks or page views, this event shows that the user has completed the booking process and become a qualified lead.

Using this event as a conversion helps Google Ads optimize campaigns for users who are more likely to book an appointment, improving the quality of leads and increasing the return on advertising spend.