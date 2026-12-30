# Jira Service Management – Environment and Portal Setup

In this lab, I configured a Jira Service Management environment to simulate an enterprise IT help desk. I established a service desk, configured customer access, and validated the ticket submission process from both the end-user and technician perspectives.

## Environments and Technologies Used

<p align="left">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/windows11/windows11-original-wordmark.svg" width="50" />
  &nbsp;&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/jira/jira-original-wordmark.svg" width="50" />
</p>

- Jira Service Management (Cloud)
- IT Service Management (ITSM)
- Jira Customer Portal
- Windows 11

## Lab Objectives

- Configure an IT help desk environment.
- Establish customer access.
- Navigate the customer-facing support portal.
- Submit an IT support request.
- Verify ticket creation from the technician's perspective.

## Lab Walkthrough

### 1. IT Help Desk Setup

I created an IT Help Desk service space using the IT Service Management template. This environment serves as a centralized location for managing incoming support requests.

![IT Help Desk](screenshots/01-service-space.png)

---

### 2. Adding a Customer

I navigated to Customers and selected Add customers. I used a secondary email address to simulate an employee requesting IT assistance.

![Customer Invitation](screenshots/02-invite-customer.png)

I verified that the customer invitation was successfully issued.

![Invitation Status](screenshots/03-invitation-status.png)

---

### 3. Customer Account Registration

I created a fictional employee account named Alex Morgan to simulate an end user interacting with the IT help desk.

![Customer Registration](screenshots/04-customer-registration.png)

---

### 4. Customer Portal Access

I signed into the customer portal and reviewed the available support request categories. I selected Get IT help to report a technical issue.

![Customer Portal](screenshots/05-customer-portal.png)

---

### 5. Submitting a Support Ticket

Acting as an end user, I submitted a support request describing a Windows 11 workstation experiencing website connectivity issues.

The request included a summary, symptoms, and the impact on the employee's ability to perform daily tasks.

![Support Request](screenshots/06-submit-support-request.png)

---

### 6. Verifying Ticket Creation

I returned to the technician interface and accessed the Unassigned Tickets queue to verify that the customer request was successfully received.

| Ticket Information | Details |
|---|---|
| Ticket ID | HELP-1 |
| Reporter | Alex Morgan |
| Issue | Unable to access websites on Windows 11 workstation |
| Assignee | Unassigned |
| Status | Waiting for support |

![Incoming Ticket](screenshots/07-verify-incoming-ticket.png)

---

## Skills Demonstrated

- Jira Service Management Administration
- IT Service Management (ITSM)
- Customer Account Management
- Customer Portal Navigation
- Service Request Submission
- Ticket Queue Management

## Conclusion

Successfully established a functional Jira Service Management environment and validated the ticket submission process from customer request creation to technician intake.
