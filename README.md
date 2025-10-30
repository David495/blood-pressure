# Blood Pressure Monitoring System

A comprehensive, professional blood pressure monitoring database system designed for hospital/clinical use. This is a single-page web application that stores all data locally in your browser using localStorage.

## Features

### 1. Patient Registration
- Complete patient information capture (name, address, age, sex, occupation, phone)
- Blood pressure readings (systolic and diastolic)
- Automatic card number generation (format: CARD-YYYY-####)
- Real-time pressure status calculation
- Automatic pulse pressure calculation
- Duplicate patient detection
- Form validation with error messages

### 2. Blood Pressure Status Categories
The system automatically categorizes blood pressure readings:
- **Normal**: Systolic <120 AND Diastolic <80
- **Elevated**: Systolic 120-129 AND Diastolic <80
- **Stage 1 Hypertension**: Systolic 130-139 OR Diastolic 80-89
- **Stage 2 Hypertension**: Systolic ≥140 OR Diastolic ≥90
- **Hypotension**: Systolic <90 OR Diastolic <60
- **Hypertensive Crisis**: Systolic >180 OR Diastolic >120

### 3. Dashboard
- Total patient count
- Normal BP count
- High-risk patient alerts
- Average systolic pressure
- Pressure status distribution chart (pie chart)
- Age group distribution chart (bar chart)
- Recent patient registrations list

### 4. Search & Filter
- Search by name, card number, or phone
- Filter by pressure status
- Filter by date range
- Sortable table columns
- Pagination (10/25/50 records per page)
- Real-time search with debouncing

### 5. Patient Management
- **View Details**: Complete patient information with BP gauge
- **Edit Records**: Update all patient information
- **Delete Records**: Remove patient records with confirmation
- **Print**: Print-friendly patient details

### 6. Statistics & Analytics
- Overall statistics (total patients, averages)
- Gender distribution chart
- Pressure status breakdown
- Age group analysis
- Average BP readings

### 7. Data Management
- **Export**: Download all data as CSV file
- **Import**: Upload CSV to restore/add records
- **Storage Monitor**: Track localStorage usage
- **Clear All**: Master reset with double confirmation
- **Backup Reminders**: Track last backup date

## Getting Started

### Installation
1. Download all files to a folder:
   - `index.html`
   - `styles.css`
   - `app.js`

2. Open `index.html` in a modern web browser (Chrome, Firefox, Safari, or Edge)

3. No server or installation required - runs entirely in your browser!

### First Use
1. Click "Register" in the navigation
2. Fill in patient information
3. Enter blood pressure readings
4. Click "Register Patient"
5. View the patient on the Dashboard

## User Guide

### Registering a Patient
1. Navigate to the **Register** section
2. Fill in all required fields (marked with *)
3. Enter systolic and diastolic pressure readings
4. The system will automatically:
   - Calculate pressure status
   - Calculate pulse pressure
   - Check for duplicate patients
   - Generate a unique card number
5. Click "Register Patient" to save

### Searching for Patients
1. Navigate to the **Search** section
2. Use the search box to find patients by:
   - Name (partial match)
   - Card number
   - Phone number
3. Apply filters:
   - Pressure status
   - Date range
4. Click column headers to sort
5. Use pagination to navigate results

### Viewing Patient Details
1. Find the patient in the Search section
2. Click the "View" button
3. See complete patient information
4. Print the record if needed

### Editing Patient Records
1. Find the patient in the Search section
2. Click the "Edit" button
3. Update any information
4. Click "Save Changes"

### Exporting Data
1. Navigate to **Settings**
2. Click "Export to CSV"
3. Save the file to your computer
4. **Important**: Do this regularly to backup your data!

### Importing Data
1. Navigate to **Settings**
2. Click "Import from CSV"
3. Select your CSV file
4. Data will be added to existing records

## Keyboard Shortcuts
- **Ctrl+N**: Open Register Patient form
- **Ctrl+F**: Open Search with focus on search box
- **Escape**: Close modal windows

## Data Structure

### Patient Record Format
```javascript
{
  cardNumber: "CARD-2025-0001",
  name: "John Doe",
  address: "123 Main St, City",
  age: 45,
  sex: "Male",
  dateOfExam: "2025-10-30",
  occupation: "Engineer",
  phone: "+12345678901234",
  systolic: 135,
  diastolic: 88,
  pulsePressure: 47,
  pressureStatus: "Stage 1 Hypertension",
  timestamp: 1698672000000
}
```

### CSV Export Format
The exported CSV file contains the following columns:
- Card Number
- Name
- Address
- Age
- Sex
- Date
- Occupation
- Phone
- Systolic
- Diastolic
- Pulse Pressure
- Status

## Important Notes

### Data Storage
- All data is stored in your browser's localStorage
- Data persists across browser sessions
- Clearing browser data will delete all records
- Maximum storage: ~5-10 MB (varies by browser)
- The system monitors storage usage and warns when approaching limits

### Data Backup
- **CRITICAL**: Regularly export your data to CSV
- Browser updates or cache clearing can delete data
- Keep multiple backup copies
- Store backups in a secure location

### Privacy & Security
- Data never leaves your computer
- No internet connection required after initial load
- Ensure compliance with local healthcare data regulations (HIPAA, GDPR, etc.)
- Do not use on shared/public computers without proper security measures

### Browser Compatibility
Tested and working on:
- Google Chrome (recommended)
- Mozilla Firefox
- Microsoft Edge
- Safari

### Limitations
- No multi-user support
- No cloud synchronization
- No automatic backups
- Storage limited by browser localStorage capacity
- Data is device-specific (not synced across devices)

## Medical Disclaimer

⚠️ **IMPORTANT MEDICAL DISCLAIMER**

This system is designed for **record-keeping purposes only** and is **NOT**:
- A medical diagnostic tool
- A substitute for professional medical advice
- A replacement for proper medical equipment
- Certified for clinical decision-making

**Always consult qualified healthcare professionals for:**
- Medical diagnosis
- Treatment decisions
- Blood pressure interpretation
- Health concerns

The developers assume no liability for medical decisions made using this system.

## Troubleshooting

### Problem: Data disappeared
**Solution**: Check if browser data was cleared. Restore from CSV backup.

### Problem: Cannot register new patients
**Solution**: Check storage usage in Settings. Export and clear old data if needed.

### Problem: Search not working
**Solution**: Refresh the page. Ensure JavaScript is enabled.

### Problem: Charts not displaying
**Solution**: Ensure you have patient data registered. Refresh the page.

### Problem: Export button not working
**Solution**: Check browser permissions for file downloads.

## Technical Details

### Technologies Used
- HTML5
- CSS3 (with CSS Custom Properties)
- Vanilla JavaScript (ES6+)
- Canvas API (for charts)
- LocalStorage API

### File Structure
```
blood-pressure-system/
├── index.html          # Main HTML structure
├── styles.css          # All styling and responsive design
├── app.js             # Complete application logic
└── README.md          # This documentation
```

### Browser Storage
- **Key**: `patients` - Array of all patient records
- **Key**: `appSettings` - Application settings (last card number, backup date)

### Performance
- Optimized for up to 1000+ patient records
- Debounced search for smooth performance
- Efficient DOM manipulation
- Lazy rendering for large datasets

## Future Enhancements (Not Implemented)
- Cloud backup integration
- Multi-user support with authentication
- Advanced analytics and trends
- Appointment scheduling
- Medication tracking
- Report generation
- Mobile app version

## Support

For issues or questions:
1. Check this README first
2. Verify browser compatibility
3. Ensure JavaScript is enabled
4. Try refreshing the page
5. Check browser console for errors (F12)

## Version History

### Version 1.0.0 (Current)
- Initial release
- Complete patient management system
- Dashboard with statistics
- Search and filter functionality
- Data export/import
- Responsive design
- Accessibility features

## License

This software is provided as-is for educational and record-keeping purposes.

---

**Remember**: Always backup your data regularly by exporting to CSV!
