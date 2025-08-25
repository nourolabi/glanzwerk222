
# Design Document: Enhanced Invoicing System

## 1. Introduction
This document outlines the proposed changes to the existing Glanzwerk Rheinland invoicing system. The primary goal is to enhance the system's flexibility by allowing the selection of multiple services, the addition of custom services, and the application of manual discounts, in addition to the existing loyalty discount.

## 2. Current System Overview
The current system, implemented using Streamlit and Python, allows for the generation of invoices for a single pre-defined service. It includes a basic customer management system with visit tracking and applies a 10% loyalty discount after 5 customer visits. The invoice PDF is generated using `fpdf`.

## 3. Proposed Enhancements

### 3.1. Multiple Service Selection
Users will be able to select multiple services from a predefined list. Each selected service will have an associated quantity.

### 3.2. Custom Service Addition
Users will have the option to add services not present in the predefined list. For each custom service, the user will provide a description and a price.

### 3.3. Manual Discount Application
In addition to the existing loyalty discount, a new input field will be introduced to allow for a manual discount to be applied. This discount can be either a fixed amount or a percentage.

## 4. Technical Design

### 4.1. `app.py` Modifications

#### 4.1.1. Data Structures
- The `SERVICE_PRICES` dictionary will remain for predefined services.
- A new data structure will be introduced to hold selected services. This will likely be a list of dictionaries, where each dictionary represents a service item and contains `{'description': str, 'price': float, 'quantity': int}`.
- A new variable will store the manual discount amount and type (fixed/percentage).

#### 4.1.2. User Interface (UI) Changes
- **Service Selection:** Replace the single `st.selectbox` with a mechanism that allows adding multiple services. This could involve:
    - A `st.multiselect` for predefined services, combined with a quantity input for each.
    - Or, a dynamic 


add-button that adds selected services to a list displayed on the UI.
- **Custom Service Input:** Add text input fields for custom service description and price, along with an 


add-button for each custom service.
- **Discount Input:** Add a numerical input field for the discount value and a radio button or selectbox to choose between percentage and fixed amount.

#### 4.1.3. Logic Changes
- **Service Price Calculation:** The `net_price` calculation will need to iterate through all selected services (predefined and custom) and sum their total prices (price * quantity).
- **Discount Application:**
    - The existing loyalty discount logic will remain.
    - The manual discount will be applied after the loyalty discount. The calculation will need to consider whether it's a percentage or a fixed amount.
    - The `total_price` will be `gross_price - loyalty_discount - manual_discount`.
- **Invoice Data Structure:** The `invoice_data` dictionary will need to be updated to include:
    - A list of dictionaries for selected services, each containing `description`, `quantity`, `unit_price`, and `total_price` for that item.
    - `manual_discount_type` (e.g., 



`percentage` or `fixed`)
    - `manual_discount_value`
    - `manual_discount_amount` (calculated value).

### 4.2. `pdf_generator_new.py` Modifications

#### 4.2.1. Data Handling
- The `generate_invoice_pdf_new` function will receive the updated `invoice_data` dictionary, which now includes a list of selected services and manual discount details.

#### 4.2.2. PDF Layout Changes
- **Service Table:** The `service_table` function will need to be updated to iterate through the list of services in `invoice_data` and display each service as a separate row in the table. It will need to handle the description, quantity, unit price, and total price for each item.
- **Discount Display:** The PDF will need to clearly display the applied manual discount, indicating whether it was a percentage or a fixed amount, in addition to the loyalty discount.

## 5. Implementation Plan

1.  **Modify `app.py`:**
    *   Update UI for multiple service selection and custom service input.
    *   Implement logic for adding services to a list.
    *   Add UI for manual discount input (value and type).
    *   Update price calculation to handle multiple services and manual discounts.
    *   Adjust `invoice_data` structure.
2.  **Modify `pdf_generator_new.py`:**
    *   Update `service_table` to loop through services.
    *   Display manual discount in the PDF.
3.  **Testing:**
    *   Thoroughly test all new functionalities.
    *   Verify PDF output for various scenarios.

## 6. Future Considerations
- Storing predefined services in a database for easier management.
- More advanced discount options (e.g., per-service discount).
- User authentication and invoice history viewing.


