# Privacy Policy for AHD - Time Tracker

**Last Updated:** 2025-11-09

## 1. Introduction

This Privacy Policy describes how **AsiaHabit Digital Co.,Ltd.** ("we," "us," or "our") collects, uses, and handles information when you use our Google Chrome extension, "AHD - Time Tracker" (the "Extension").

This Extension is intended for **internal use only** by authorized employees and contractors of AsiaHabit Digital Co.,Ltd. Its purpose is to work in conjunction with our internal desktop time-tracking application to log work hours accurately.

By installing and using the Extension, you agree to the collection and use of information in accordance with this policy.

## 2. Information We Collect

The Extension is designed with privacy as a priority and collects a minimal amount of data necessary for its operation.

We collect the following information:

* **Domain Name of the Active Tab:** The Extension identifies the domain name (e.g., `github.com`, `google.com`) of the website you are actively viewing.

We **DO NOT** collect:

* The full URL, including specific paths, parameters, or fragments.
* Any personally identifiable information (PII) such as your name, email address, or user ID.
* Your browsing history.
* Data from forms you fill out.
* Cookies, passwords, or any other content from the websites you visit.

## 3. How We Use Your Information

The sole purpose of collecting the domain name is to categorize your work activity for time-logging. The process is as follows:

1. The Extension detects the domain of your active tab.
2. It sends this domain name to a locally running desktop application on your own computer (at `http://127.0.0.1:5000`).
3. The desktop application uses this domain to classify the activity (e.g., "Development," "Communication") and log the time spent.

This information is used exclusively for internal project management and payroll purposes within AsiaHabit Digital Co.,Ltd.

## 4. Data Sharing and Disclosure

The information collected by the Extension is **not shared with or sold to any third parties.**

The data (the domain name) is transmitted only from the Extension to the local application running on your machine. It does not leave your computer via the Extension. The subsequent handling and uploading of aggregated time logs to our secure company systems (Google BigQuery) are managed by the desktop application, not the Extension itself.

## 5. Data Storage and Security

The Extension **does not store any data**. It holds the domain name in memory only for the brief moment required to send it to the local desktop application. No data is written to your hard drive or retained by the Extension after transmission.

We are committed to ensuring that your information is secure. The communication between the Extension and the local desktop application occurs over a local loopback network interface, meaning the data does not travel over the public internet.

## 6. User Rights and Choices

As the Extension is a tool for internal company use, your rights regarding the data are governed by your employment or contractor agreement with AsiaHabit Digital Co.,Ltd. and our internal data policies.

You can stop the collection of information at any time by:

* Disabling or uninstalling the Extension from your Chrome browser.
* Stopping the companion desktop time-tracking application.

## 7. Changes to This Privacy Policy

We may update our Privacy Policy from time to time. We will notify you of any changes by posting the new Privacy Policy on this page and updating the "Last Updated" date at the top. You are advised to review this Privacy Policy periodically for any changes.

## 8. Contact Us

If you have any questions about this Privacy Policy, please [contact](../../README.md#️-contact-us) our internal IT or HR department.
