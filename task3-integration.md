# Task 3 – Integration Design

## Overview

When a user submits the consultation form on the OrthoNow website, the information is sent to HubSpot CRM. HubSpot stores the lead details, including the patient's name, phone number, and selected specialty.

After the lead is created, HubSpot triggers a workflow that sends the patient's information to the Karix WhatsApp API. Karix delivers an instant WhatsApp confirmation message to the patient with the appointment details.

At the same time, the form submission triggers a Google Tag Manager (GTM) event. GTM forwards this event to Google Analytics 4 (GA4) for reporting and to Google Ads as a conversion event. This allows the marketing team to measure campaign performance and optimize advertising based on successful consultation bookings.

This integration creates a smooth process where patient information is securely stored, confirmation messages are sent automatically, and marketing conversions are accurately tracked.