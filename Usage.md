This guide explains how employees use the application and details the guest self-check-in process so staff can assist customers when needed. The guide follows the standard lifecycle and workflow of a booking within the application.

***

# Booking workflow

This section outlines the complete lifecycle of a booking, detailing each stage from creation to completion, including confirmation, self-check-in, check-in, and cancellation processes.

## 0. Main screen

The main screen is the central hub displaying all assigned accommodations and their respective bookings.

> ![Main screen](images/usage/0_main_screen.png)
>
> 1.  **Account menu** — Allows changing the user password and logging out of the application.
> 2.  **Calendar / Date changer** — Allows navigating the calendar view to a different month, week, or day. Defaults to the current date view.
> 3.  **Calendar / View changer** — Switches between month, week, and day calendar layouts.
> 4.  **Calendar** — Displays bookings for assigned accommodations within the selected date range.
> 5.  **Calendar / Booking** — Bookings appear as colored blocks showing the guest count and titular name. Block colors indicate booking status (e.g., draft, confirmed, cancelled). Click a booking to open the editor, drag to change dates, or resize to adjust duration.
> 6.  **Table** — Displays calendar bookings in a structured tabular format for detailed information review.
> 7.  **Table / Column movement** — Reorder columns by dragging headers to a new position. Preferences are saved automatically.
> 8.  **Table / Column sorting** — Sort columns by clicking header arrows. Direction indicates sort order, which is saved for future sessions.
> 9.  **Table / Column filtering** — Filter columns via the funnel icon in the header. The table and calendar update dynamically, saving preferences for future sessions.
> 10. **Splitter** — Resizes the table and calendar views by dragging the divider between them.

## 1. Booking creation

Bookings are created directly from the main screen by clicking and dragging (1) across the calendar grid to select the desired date range and accommodation. This generates a new empty booking within the specified parameters.

![Booking creation](images/usage/1_booking_creation/1.png)

## 2. Booking editor

The booking editor opens when clicking any booking in the calendar or table, enabling staff to modify guest details, dates, and status.

### 2.1. Dirty booking editor

The editor is dirty when unsaved changes exist.

> ![Dirty booking editor](images/usage/2_booking_editor/1.png)
>
> 1.  **Dialog** — Centered modal window containing the booking editor interface.
> 2.  **Header / Back button** — Closes the editor and returns to the main screen.
> 3.  **Header / Save-Discard button** — Saves or discards pending changes made to the booking.
> 4.  **Editor / Booking details** — Editable fields for core booking information.
> 5.  **Editor / Payment details** — Editable fields for payment tracking.
> 6.  **Communications logs** — History of communications sent to SES (confirmations, check-ins, cancellations).
> 7.  **Editor / Required fields** — Identifies mandatory fields for the booking.
> 8.  **Editor / Confirmation-Check-in required fields** — Color-coded indicators for fields required prior to confirmation or check-in. Hovering displays specific requirement timing.
> 9.  **Action buttons** — Triggers actions such as confirming, checking in, cancelling, or requesting self-check-in.

### 2.2. Clean booking editor

The editor is clean when no unsaved changes exist.

> ![Clean booking editor](images/usage/2_booking_editor/2.png)
>
> 1.  **Export button** — Available when there are no unsaved changes; exports booking details to PDF or JSON format (see [Export Section](#9-export)).
> 2.  **Action buttons** — Contextual buttons that appear based on booking status. In this view, all requirements for self-check-in are met, displaying the "Request self check-in" button.
> 3.  **Person editor button** — Opens the person editor to manage guest details.

## 3. Person editor

Accessed from the booking editor via the button next to the guest count input, the person editor manages guest information.\
Only the titular is required to be present for booking confirmation.

### 3.1. Editor

Allows staff to edit guest details, including name, contact information, and document data.

> ![Person editor](images/usage/3_person_editor/1.png)
>
> 1.  **Dialog** — Centered modal window for guest management.
> 2.  **Scan button** — Automatically populates guest details by scanning an ID document (functions similarly to the [scanning step](#221-scanning-the-document) in self-check-in).
> 3.  **Discard/Save button** — Discards or saves changes to the guest's profile.
> 4.  **Required asterisk** — Indicates mandatory fields required for saving.
> 5.  **Confirmation/Check-in required fields** — Color-coded markers indicating fields required for confirmation or check-in. Hover for details.
> 6.  **Required contact methods** — Indicates that at least one contact method is mandatory.

### 3.2. Selector

> \[!NOTE]
> The first person in the selector is always designated as the titular of the booking.

Placed on the top of the person editor, the selector allows staff to select, add, or remove guests from the booking.

> ![Person editor - 2](images/usage/3_person_editor/2.png)
>
> 1.  **Person selector** — Lists booking guests for selection. The titular appears first. Click the "+" button to add a new guest.
> 2.  **Person selector / Selected person** — Displays the guest's name with a blue indicator line when selected.
> 3.  **Person selector / Delete person** — Deletes the adjacent guest record.
> 4.  **Person selector / New person button** — Adds a new guest profile to the booking.

## 4. Confirmation

### 4.1. Requesting confirmation

Once a booking contains all required data for confirmation, click the "Confirm" button in the booking editor.

> ![Requesting confirmation](images/usage/4_confirmation/1.png)
>
> 1.  **Confirm button** — Opens the confirmation prompt dialog.
> 2.  **Confirmation dialog** — Outlines the consequences of confirming the booking and initiates the request.

### 4.2. Confirmation pending

> [!NOTE]
> Please note that the confirmation process is asynchronous and may take **up to 15 minutes to complete**.  
> Furthermore, this delay may vary depending on the configuration made by the administrator.

Upon request, the booking details are transmitted to SES. The status updates to "Pending confirmation," and the booking locks against further edits.

> ![Confirmation pending](images/usage/4_confirmation/2.png)
>
> 1.  **Read-only indicator** — Shows that the booking is locked while awaiting SES response.
> 2.  **Pending confirmation status** — Highlights that confirmation is underway with SES.
> 3.  **Communications log / Confirmation request** — Displays the status of the outgoing confirmation request (pending transmission here).
> 4.  **Action buttons** — Disabled during pending confirmation to prevent edits. The only available action is to cancel the booking, which will void the pending confirmation request.

### 4.3. Confirmation rejection

If errors exist, SES rejects the confirmation, reverting status to "Ready to confirm." The communications log details the rejection reason, allowing staff to correct errors and re-request confirmation.

> ![Confirmation rejection](images/usage/4_confirmation/3.png)
>
> 1.  **Editable** — Indicates the booking is unlocked and modifiable.
> 2.  **Ready to confirm status** — Shows the booking is ready for re-submission.
> 3.  **Communications log / Confirmation rejection** — Displays the specific rejection feedback.
> 4.  **Confirm button** — Re-initiates the confirmation request.

### 4.4. Confirmation success

Upon successful confirmation, the status updates to "Confirmed" and the booking is unlocked for further edits.

> ![Confirmation success](images/usage/4_confirmation/4.png)
>
> 1.  **Confirmed status** — Confirms successful completion of the confirmation process.
> 2.  **Communications log / Confirmation success** — Records successful transmission.

## 5. Request self-check-in

> \[!NOTE]
> The guest-facing self-check-in process is detailed in [Annex A](#annex-a-self-check-in-process).

### 5.1. Requesting self-check-in

Generates a secure URL allowing guests to independently input their personal details.

> ![Requesting self-check-in](images/usage/5_request_self_check_in/1.png)
>
> 1.  **Request self-check-in button** — Initiates the link generation process.
> 2.  **Request self-check-in dialog** — Explains process implications and allows confirmation.
> 3.  **Request self-check-in dialog / Booking start date alert** — Appears if the booking start date differs from the current date. Allows proceeding, though regulations typically require transmission on the start date.

### 5.2. Self-check-in access link

Once requested, a unique link is generated for guest data entry and can be copied and shared with the guests.

> ![Request self check in - 2](images/usage/5_request_self_check_in/2.png)
>
> 1.  **Security notice** — Warns that the link grants direct access to modify booking details and must remain private.
> 2.  **Link** — The unique self-check-in URL. Clicking copies it directly to the clipboard.

## 6. Reviewing self-check-in

> \[!NOTE]
> If your administrator disables manual review, bookings automatically check in upon guest completion, rendering this section inapplicable.

### 6.1. Self-check-in completed

When guests complete self-check-in, the status updates to ready to check in (blue), and self-check-in is disabled to lock the guest-facing access link.

> ![Self-check-in completed](images/usage/6_review_self_check_in/1.png)
>
> 1.  **Change in color in calendar** — Booking color shifts to blue indicating readiness for check-in.
> 2.  **Self-check-in requested** — Toggled to no, disabling further modifications via the initial access link.
> 3.  **Ready to check-in status** — Indicates the booking is prepared for final check-in.

### 6.2. Reviewing guest details

Accessing the person editor displays all completed guest information for review and potential modification.

> ![Reviewing guest details](images/usage/6_review_self_check_in/2.png)
>
> 1.  **All guests information completed** — Displays the complete guest list.
> 2.  **View signature button** — Opens a dialog displaying the guest's submitted signature image.

### 6.3. Viewing guest signature

Accessing the signature viewer allows staff to review the guest's submitted digital signature during self-check-in.

> ![Viewing guest signature](images/usage/6_review_self_check_in/3.png)
>
> 1.  **Signature dialog** — Modal displaying the submitted signature image.
> 2.  **Signature image** — The graphical signature provided by the guest.
> 3.  **Signature metadata** — Timestamp and submission details.

## 7. Check-in

### 7.1. Requesting check-in

Once all requirements are satisfied, check-in can be requested from the booking editor.

> ![Request check-in](images/usage/7_check_in/1.png)
>
> 1.  **Check-in button** — Opens the check-in confirmation dialog.
> 2.  **Check-in dialog** — Explains process implications and initiates check-in.
> 3.  **Check-in dialog / Booking start date alert** — Warns if the start date differs from today, while permitting continued processing.
> 4.  **Check-in dialog / Buttons** — Controls to submit check-in or cancel.

### 7.2. Check-in pending

> [!NOTE]
> Please note that the check-in process is asynchronous and may take **up to 15 minutes to complete**.  
> Furthermore, this delay may vary depending on the configuration made by the administrator.

Upon submission to SES, status updates to "Pending check in" and the record locks for editing.

> ![Check-in pending](images/usage/7_check_in/2.png)
>
> 1.  **Read-only indicator** — Shows the booking is locked pending SES response.
> 2.  **Pending check-in status** — Indicates active check-in processing.
> 3.  **Communications log / Check-in request** — Shows request status (pending transmission here).

### 7.3. Check-in success

> \[!NOTE]
> Check-in failures follow the same resolution steps as [confirmation rejection](#43-confirmation-rejection).

Following successful check-in, status changes to "Checked in" and remains permanently locked as the final workflow step.

> ![Check in - 3](images/usage/7_check_in/3.png)
>
> 1.  **Read-only indicator** — Indicates the record is permanently locked.
> 2.  **Checked in status** — Confirms successful check-in completion.
> 3.  **Communications log / Check-in success** — Records successful transmission.

## 8. Cancellation

> \[!WARNING]
> If no prior communications (confirmation/check-in) were attempted, the booking is permanently deleted rather than cancelled.\
> The button changes from orange ("Cancel") to red ("Delete") with a corresponding warning dialog.

### 8.1. Requesting cancellation

Requests cancellation of a booking, which is then transmitted to SES for processing.

> ![Requesting cancellation](images/usage/8_cancellation/1.png)
>
> 1.  **Cancel button** — Opens the cancellation dialog.
> 2.  **Cancellation dialog** — Explains cancellation consequences.
> 3.  **Cancellation dialog / Irreversible action alert** — Warns that cancellation cannot be undone.
> 4.  **Cancellation dialog / Buttons** — Options to confirm cancellation or abort.

### 8.2. Cancellation pending

> \[!NOTE]
> If there are no successful communications with SES, cancellation occurs immediately.

The cancellation request has not yet been validated by SES.

#### 8.2.1. Cancellation not sent

The cancellation request is pending transmission to SES.

> ![Cancellation not sent](images/usage/8_cancellation/2.png)
>
> 1.  **Pending cancellation status** — Indicates awaiting transmission to SES.
> 2.  **Communications log / Cancellation request** — Shows pending request status.

#### 8.2.2. Cancellation sent

The cancellation request has been sent to SES and is awaiting response. Any successful prior communications (confirmation/check-in) are pending voiding.

> ![Cancellation sent](images/usage/8_cancellation/3.png)
>
> 1.  **Communications log / Cancellation request** — Shows request sent to SES, awaiting response.
> 2.  **Communications log / Other successful requests** — Indicates prior successful communications are pending voiding due to cancellation.

### 8.3. Cancellation success

The cancellation request has been successfully processed by SES, and the booking is now marked as cancelled.

> ![Cancellation success](images/usage/8_cancellation/4.png)
>
> 1.  **Communications log / Other communications voided** — Confirms prior communications are voided.
> 2.  **Communications log / Cancellation success** — Confirms successful cancellation.
> 3.  **No action buttons** — Indicates no further actions are available on cancelled bookings.

### 8.4. Cancelled bookings appearance

Cancelled bookings appear greyed out across calendar and table views. They remain accessible for viewing details but accept no further actions. They can be filtered out via the status column filter.

![Cancelled bookings](images/usage/8_cancellation/5.png)

## 9. Export

### 9.1. Export menu

When there are no unsaved changes, the export button becomes available in the booking editor.

> ![Export menu](images/usage/9_export/1.png)
>
> 1.  **Export button** — Opens the export format menu.
> 2.  **Export menu** — Selection menu for PDF or JSON export formats.

### 9.2. Exporting to JSON

When JSON is selected, a dialog displays the booking data in a hierarchical tree structure, allowing for easy navigation and copying.

> ![Export to JSON](images/usage/9_export/2.png)
>
> 1.  **JSON tree** — Hierarchical tree structure displaying booking data.
> 2.  **Expand/collapse buttons** — Controls for navigating JSON depth.
> 3.  **Copy button** — Copies raw JSON data to the clipboard.

### 9.3. Exporting to PDF

> \[!NOTE]
> If digital signatures are disabled by the administrator or check-in bypassed self-check-in, the PDF replaces the digital signature with a physical signature box.\
> This allows guests to sign the document physically upon arrival, ensuring compliance with legal requirements.

Opens a PDF viewer dialog displaying formatted booking documents.

![Export to PDF](images/usage/9_export/3.png)

***

# Annex A: Self-check-in Process

This section outlines the guest self-check-in workflow, enabling staff to support customers during assistance requests.

## 1. Booking details verification

> ![Booking details verification](images/usage/a_self_check_in/1_booking_verification/1.png)
>
> 1.  **Current step indicator** — Highlights active step in the workflow.
> 2.  **Stepper** — Shows remaining progress steps.
> 3.  **Step content** — Main content area for the current step.
> 4.  **Step content / Calendar** — Displays booking dates.
> 5.  **Step content / Details** — Summary of booking parameters.
> 6.  **Step content / Verification acknowledgment** — Mandatory checkbox confirming booking details are correct.
> 7.  **Step content / Next button** — Proceeds to the subsequent step.

## 2. Guest details input

### 2.1. Default input mode selector

> ![Default input mode selector](images/usage/a_self_check_in/2_info_input/1.png)
>
> 1.  **Selector** — Main selection control for input mode.
> 2.  **Selector / Scan mode** — Selects automated ID scanning.
> 3.  **Selector / Manual mode** — Selects manual form entry.

### 2.2. Scan mode

> \[!NOTE]
> Skipped automatically if manual mode is selected.

#### 2.2.1. Scanning the document

> ![Scanning the document](images/usage/a_self_check_in/2_info_input/2.png)
>
> 1.  **Booking details summary** — Overview of booking parameters.
> 2.  **Sub-stepper** — Tracks guest entry progress.
> 3.  **Scanner** — Camera viewfinder with document frame.
> 4.  **Scanner / Scan guidance** — On-screen instructions for alignment.
> 5.  **Scanner / Scan buttons** — Captures document data or toggles manual mode.

#### 2.2.2. Scan failure

> ![Scan failure](images/usage/a_self_check_in/2_info_input/3.png)
>
> 1.  **Error message** — Indicates scan failure and offers retry or manual mode options.

### 2.3. Manual mode

> ![Manual mode](images/usage/a_self_check_in/2_info_input/4.png)
>
> 1.  **Person editor** — Guest data entry form.
> 2.  **Person editor / Required fields** — Highlights mandatory fields based on document input.
> 3.  **Person editor / Error messages** — Explains validation errors.
> 4.  **Person editor / Scan button** — Returns to document scanning.
> 5.  **Person editor / Discard/Next button** — Discards changes or proceeds to the next step.

## 3. Signature & submission

> \[!NOTE]
> Skipped if digital signatures are disabled by the administrator.

### 3.1. Signature required guest list

> ![Signature required list](images/usage/a_self_check_in/3_digital_signature/1.png)
>
> 1.  **Signature required list** — Displays guests pending digital signature.
> 2.  **Signature required list / Sign button** — Opens the digital signature pad.

### 3.2. Signature pad

> ![Signature pad](images/usage/a_self_check_in/3_digital_signature/2.png)
>
> 1.  **Signature pad** — Digital touch/mouse signature capture canvas.
> 2.  **Disclaimer** — Legal acceptance text.
> 3.  **Action buttons** — Discard or submit signature.

### 3.3. Signature viewer

> ![Signature viewer](images/usage/a_self_check_in/3_digital_signature/3.png)
>
> 1.  **Signature image** — Submitted signature rendering.
> 2.  **Signature metadata** — Timestamp and submission details.

### 3.4. Submission

> ![Submission](images/usage/a_self_check_in/3_digital_signature/4.png)
>
> 1.  **Completed signature list** — Confirms all guests have signed.
> 2.  **Submission button** — Submits guest data and signatures to the accommodation.

## 4. Completion

Confirmation screen indicating successful completion of the self-check-in process. Guests may now exit the application.

![Completion](images/usage/a_self_check_in/4_completion.png)

# Annex B: Booking Lifecycle

The diagram below illustrates the lifecycle of a booking, showing its various states (color-coded by status) and the available actions represented as directed arrows between states.

*Note: This diagram is purely informative to help the staff understand the operational workflow.*

![Booking lifecycle](images/usage/booking_states.png)
