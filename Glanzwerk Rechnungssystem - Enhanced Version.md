# Glanzwerk Rechnungssystem - Enhanced Version

## Overview
This is an enhanced version of the Glanzwerk Rheinland invoicing system that supports multiple services, custom services, and manual discounts in addition to the existing loyalty discount system.

## New Features

### 1. Multiple Service Selection
- Users can now select multiple predefined services
- Each service can have a different quantity
- Services are displayed in a list with individual remove buttons

### 2. Custom Service Addition
- Users can add custom services not in the predefined list
- Custom services require a description and price
- Custom services are treated the same as predefined services in calculations

### 3. Manual Discount System
- Three discount types available:
  - No discount
  - Percentage discount (%)
  - Fixed amount discount (€)
- Manual discounts are applied in addition to loyalty discounts
- Discounts are clearly displayed in both the preview and PDF

### 4. Enhanced PDF Generation
- PDF now displays multiple services in a table format
- Each service shows quantity, unit price, and total
- Both loyalty and manual discounts are clearly itemized
- Professional invoice layout maintained

## Technical Improvements

### Files Modified
1. **app_enhanced.py** - Main Streamlit application with enhanced UI
2. **pdf_generator_enhanced.py** - Updated PDF generator for multiple services

### Key Changes
- Session state management for service list
- Dynamic service addition/removal
- Enhanced price calculation logic
- Improved PDF table generation
- Better error handling and user feedback

## Installation & Usage

### Prerequisites
```bash
pip install streamlit fpdf2
```

### Running the Application
```bash
streamlit run app_enhanced.py --server.port 8501 --server.address 0.0.0.0
```

### Usage Instructions
1. Enter customer name and vehicle number
2. Add services using either:
   - Predefined services dropdown with quantity
   - Custom service with description and price
3. Optionally apply manual discount
4. Generate invoice to see preview and download PDF

## Database
The system uses SQLite for customer and visit tracking:
- Customer loyalty discounts still apply after 5 visits
- Visit tracking works the same as before
- Database schema unchanged

## Deployment
The enhanced system is fully compatible with Streamlit Cloud and maintains all existing deployment capabilities.

## Features Comparison

| Feature | Original | Enhanced |
|---------|----------|----------|
| Single Service | ✅ | ✅ |
| Multiple Services | ❌ | ✅ |
| Custom Services | ❌ | ✅ |
| Loyalty Discount | ✅ | ✅ |
| Manual Discount | ❌ | ✅ |
| PDF Generation | ✅ | ✅ (Enhanced) |
| Service Management | ❌ | ✅ |

## Future Enhancements
- Service templates for common combinations
- Discount rules engine
- Invoice history and search
- Customer management interface
- Multi-language support

