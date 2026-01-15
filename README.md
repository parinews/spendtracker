# Spend Track

A web-based expense tracking application that helps you categorize and analyze your bank transactions from Excel statements.

## Features

- **Excel File Upload**: Upload bank statements in Excel format (.xlsx, .xls)
- **Transaction Categorization**: Assign categories and merchant names to transactions
- **Autocomplete/Predictive Text**: Smart suggestions for merchant names as you type
- **Visual Analytics**: Interactive pie chart showing spending breakdown by category
- **Data Persistence**: All data stored locally in browser localStorage
- **Merchant Memory**: Automatically remembers merchant names and categories for future transactions
- **Same-Month Prefilling**: Automatically prefills merchant and category for all transactions with matching narration within the same month
- **Month Management**: Organize transactions by month with easy navigation
- **Indian Date Format Support**: Handles DD/MM/YY date format from Indian bank statements
- **Visual Feedback**: Color-coded approve buttons indicate saved vs unsaved states

## Requirements

- Modern web browser (Chrome, Firefox, Safari, Edge)
- Excel files with specific column structure (see below)

## Excel File Format

Your Excel file must have the following columns in this exact order:

1. Date
2. Narration
3. Chq./Ref.No.
4. Value Dt
5. Withdrawal Amt.
6. Deposit Amt.
7. Closing Balance

**Date Format**: The application supports Indian date format (DD/MM/YY or DD/MM/YYYY)

## Usage

### Uploading a Bank Statement

1. Click on the "Upload Bank Statement" area or drag and drop your Excel file
2. The application will automatically:
   - Parse the file
   - Extract withdrawal transactions
   - Determine the month from the transaction dates
   - Prefill merchant names and categories for transactions matching previously saved narrations
   - Display the transactions in a table

### Categorizing Transactions

1. **Select a Month**: Use the dropdown to select which month's transactions to view
2. **Assign Merchant Names**: 
   - Type the merchant name in the "Merchant" column
   - **Autocomplete Suggestions**: As you type, you'll see suggestions from previously saved merchant names
   - Click on a suggestion to select it, or continue typing to create a new merchant name
   - Click the "Approve" button to save the merchant name
   - The button shows "Approve" (lighter green) when there are unsaved changes
   - The button shows "Approved" (darker green) when the merchant name is saved
   - If changing an existing merchant name, you'll be prompted to choose how to apply the change
3. **Assign Categories**:
   - Select a category from the dropdown in the "Category" column
   - To create a new category, select "+ New Category" from the dropdown
   - **Same-Month Prefilling**: Once you approve a merchant name and select a category for one transaction, all other transactions in the same month with the same narration will be automatically prefilled with the same merchant and category
4. **Save Changes**: Click the "Save Changes" button to persist your categorizations

### Viewing Analytics

- Once all transactions are categorized, a pie chart will automatically appear
- The chart shows spending breakdown by category
- Categories are sorted by amount (highest to lowest)
- Legend displays category names and amounts
- Legend is positioned to the right of the pie chart, sorted by amount (descending)

### Managing Data

- **Save Changes**: Saves current month's data and updates merchant memory
- **Reset Month**: Deletes all data for the currently selected month
- **Clear All Data**: Removes all months, merchants, and categories (use with caution!)

## Features in Detail

### Merchant Name Approval

- **Autocomplete/Predictive Text**: 
  - As you type, the system suggests merchant names from your database
  - Suggestions appear in a dropdown below the input field
  - Click on a suggestion to select it, or continue typing to add a new merchant
  - Shows up to 10 matching suggestions based on what you type
- **Approve Button States**:
  - **"Approve" (Lighter Green)**: Shown when there's an unsaved merchant name change
  - **"Approved" (Darker Green)**: Shown when the merchant name is already saved
  - Button color and text update in real-time as you type
- **Approval Process**:
  - Type merchant names without triggering popups
  - Click "Approve" to save the merchant name
  - If changing an existing merchant, you can choose to:
    - Apply to only this transaction
    - Apply to all transactions for this merchant
    - Apply to all uncategorized transactions with this merchant

### Category Management

- Create new categories on the fly
- Categories are saved and available for all transactions
- Categories persist across months

### Same-Month Prefilling

This powerful feature automatically fills in merchant names and categories for transactions within the same month:

- **How It Works**:
  - When you approve a merchant name AND select a category for a transaction, the system automatically identifies all other transactions in the same month with the same narration
  - Those transactions are immediately prefilled with the same merchant name and category
  - Prefilling happens in real-time as you work, not just when you save

- **Example**:
  - You have 5 transactions with narration "PAYMENT TO AMAZON" in January
  - You fill in merchant "Amazon" and category "Shopping" for the first transaction
  - The other 4 transactions are automatically prefilled with "Amazon" and "Shopping"

- **When Prefilling Triggers**:
  - When you select a category (if merchant is already approved)
  - When you approve a merchant name (if category is already selected)
  - When you save changes (final check to ensure all matching transactions are prefilled)
  - When applying changes via the override modal

- **Important Notes**:
  - Only works within the same month (doesn't affect other months)
  - Requires both merchant AND category to be set on at least one transaction
  - Only prefills transactions that are missing merchant or category (won't overwrite existing data)
  - Works in real-time - you'll see the prefilled data immediately

### Data Storage

- **Months**: Up to 6 months of transaction data are stored
- **Merchants**: Merchant name mappings are stored permanently (by narration → merchant + category)
- **Categories**: All created categories are stored permanently
- **Prefilling on Load**: When loading a saved month, transactions are automatically prefilled based on saved merchant+category combinations
- All data is stored in browser localStorage

### Statistics

The application displays:
- **Total Withdrawals**: Sum of all withdrawal amounts
- **Categorized**: Number of categorized transactions vs total
- **Categories Used**: Number of unique categories assigned

## Technical Details

### Date Parsing

The application handles multiple date formats:
- DD/MM/YY (e.g., 15/03/24)
- DD/MM/YYYY (e.g., 15/03/2024)
- Excel serial dates
- ISO date strings (from localStorage)

### Number Formatting

- All amounts are displayed in Indian number format with commas
- Amounts are rounded to whole numbers (no decimals)

### Color Scheme

- **Save Button**: Light green background (`#c8e6c8`) with black text
- **Reset/Clear Buttons**: Light red background (`#ffcccc`) with black text
- **Approve Button (Pending)**: Lighter green (`#e8f5e8`) with "Approve" text - indicates unsaved changes
- **Approve Button (Approved)**: Darker green (`#c8e6c8`) with "Approved" text - indicates saved state
- **Pie Chart**: Soft pastel colors for better visual appeal

## Browser Compatibility

- Works in all modern browsers
- Requires JavaScript enabled
- Uses localStorage (private browsing may limit functionality)

## Data Privacy

- All data is stored locally in your browser
- No data is sent to any server
- Data persists until you clear browser data or use "Clear All Data"

## Limitations

- Maximum 6 months of data stored (older months are automatically removed)
- Excel file must match exact column structure
- Only withdrawal transactions are processed
- Data is browser-specific (not synced across devices)

## Troubleshooting

### File Upload Issues

- Ensure the Excel file has the exact column headers in the correct order
- Check that dates are in DD/MM/YY format
- Verify the file is not corrupted

### Data Not Saving

- Check if you clicked "Save Changes" after making edits
- Ensure browser allows localStorage
- Try refreshing the page

### Chart Not Showing

- Ensure all transactions have categories assigned
- Check that at least one transaction exists

## Future Enhancements

Potential improvements:
- Export categorized data to Excel
- Multi-month analysis
- Budget tracking
- Recurring transaction detection
- Data export/import functionality
