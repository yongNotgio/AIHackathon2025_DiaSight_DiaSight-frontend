# Product Requirements Document (PRD)
# DiaSight - Diabetic Retinopathy Risk Assessment Platform

---

## Executive Summary

**Product Name:** DiaSight  
**Version:** 1.0  
**Document Date:** February 2026  
**Product Owner:** Medical AI Development Team  
**Target Deployment:** https://diasight.vercel.app

DiaSight is a web-based healthcare platform designed to help medical professionals assess diabetic retinopathy risk in patients through laboratory test analysis and machine learning predictions. The platform enables doctors to input patient lab data, receive AI-powered risk assessments, and maintain comprehensive audit logs of all assessments.

---

## 1. Product Overview

### 1.1 Purpose
DiaSight aims to assist healthcare providers in early detection and risk stratification of diabetic retinopathy by:
- Streamlining the assessment process for diabetic patients
- Providing ML-powered risk predictions based on laboratory values
- Maintaining comprehensive audit trails for compliance and quality assurance
- Offering data visualization for patient risk trends

### 1.2 Target Audience
- **Primary Users:** Licensed physicians and healthcare providers
- **Patient Impact:** Diabetic patients requiring retinopathy risk assessment
- **Use Case:** Clinical settings, diabetes clinics, ophthalmology practices

### 1.3 Key Success Metrics
- Number of assessments completed per doctor
- Risk prediction accuracy
- System uptime and performance
- User satisfaction ratings
- Time saved compared to manual assessment processes

---

## 2. Technical Architecture

### 2.1 Technology Stack

**Frontend:**
- React 19.1.1 (Single Page Application)
- React Router DOM 6.30.1 for navigation
- Chart.js 4.5.0 with react-chartjs-2 for data visualization
- Tailwind CSS 4.1.13 for styling
- React Hook Form 7.62.0 for form management

**Backend Services:**
- Supabase (Database + Authentication)
- PostgreSQL database
- Machine Learning API: https://diasight-deployment-1.onrender.com/predict

**Development Tools:**
- React Scripts 5.0.1 (Create React App)
- Testing Library for unit/integration tests

### 2.2 Database Schema

**Tables:**

1. **doctors**
   - `id` (uuid, primary key)
   - `email` (text, unique)
   - `password` (text)
   - `first_name` (text)
   - `last_name` (text)
   - Additional profile fields

2. **labs**
   - `lab_id` (uuid, primary key)
   - `created_by` (uuid, foreign key to doctors.id)
   - `created_at` (timestamp)
   - Patient demographics:
     - `age` (integer)
     - `sex` (integer: 1=Male, 2=Female)
     - `duration` (integer, diabetes duration in years)
   - Vital signs:
     - `sbp` (numeric, systolic blood pressure)
     - `dbp` (numeric, diastolic blood pressure)
     - `hbp` (integer: 1=No, 2=Yes, high blood pressure)
   - Glycemic control & lipids:
     - `hba1c` (numeric, hemoglobin A1c)
     - `ldl` (numeric, low-density lipoprotein)
     - `hdl` (numeric, high-density lipoprotein)
     - `cholesterol` (numeric)
     - `triglycerides` (numeric)
   - Renal function:
     - `urea` (numeric, serum urea)
     - `bun` (numeric, blood urea nitrogen)
     - `uric` (numeric, uric acid)
     - `egfr` (numeric, estimated glomerular filtration rate)
     - `ucr` (numeric, urine creatinine ratio)
   - Liver function:
     - `alt` (numeric, alanine aminotransferase)
     - `ast` (numeric, aspartate aminotransferase)

3. **risk_classification**
   - `id` (uuid, primary key)
   - `lab_id` (uuid, foreign key to labs.lab_id)
   - `risk_class` (text: "No DR", "Mild DR", "Severe DR")
   - `created_at` (timestamp)

4. **audit_logs**
   - `id` (uuid, primary key)
   - `created_at` (timestamp)
   - `doctor_id` (uuid, foreign key to doctors.id)
   - `lab_id` (uuid, foreign key to labs.lab_id)
   - `all_lab_inputs` (jsonb, complete lab data snapshot)
   - `risk_classification_id` (uuid, foreign key to risk_classification.id)
   - `risk_class` (text)
   - `action_type` (text: CREATE, UPDATE, DELETE)

### 2.3 System Integration

**ML Model API:**
- Endpoint: POST https://diasight-deployment-1.onrender.com/predict
- Input: JSON object with 18 numeric lab parameters
- Output: JSON with `prediction` field ("No DR", "Mild DR", or "Severe DR")
- Fields mapping:
  - Frontend `hba1c` → API `hb1ac`
  - Frontend `cholesterol` → API `chol`
  - Frontend `triglycerides` → API `trig`

---

## 3. Functional Requirements

### 3.1 User Authentication & Authorization

**FR-1.1: Login System**
- Must support email and password authentication
- Must authenticate against Supabase `doctors` table
- Must store authenticated doctor session in localStorage
- Must redirect authenticated users to dashboard
- Must display error message for invalid credentials

**FR-1.2: Session Management**
- Must persist login session across browser refreshes
- Must protect private routes (Dashboard, Assessments, Audit Logs)
- Must redirect unauthenticated users to login page
- Must support logout functionality
- Must clear session data on logout

**FR-1.3: Password Recovery**
- Should provide "Forgot Password" functionality
- Should support email-based password reset flow

### 3.2 Dashboard

**FR-2.1: Statistics Overview**
- Must display total lab assessments for logged-in doctor
- Must display today's lab assessments count (resets daily at midnight)
- Must show loading state while fetching data
- Must filter all statistics by current doctor's ID

**FR-2.2: Data Visualizations**
- Must display monthly assessment trends (bar chart, 12 months)
- Must display risk distribution (pie chart: No DR, Mild DR, Severe DR)
- Must update charts based on doctor's data only
- Must handle empty/zero data states gracefully

**FR-2.3: Quick Actions**
- Must provide navigation to:
  - New Patient Assessment
  - Audit Logs
  - Diabetic Retinopathy Information
- Must display current doctor's name in header

### 3.3 New Patient Assessment

**FR-3.1: Multi-Step Form**
- Must implement 5-step wizard interface:
  1. Demographics (age, sex, diabetes duration)
  2. Vital Signs & Blood Pressure (SBP, DBP, HBP)
  3. Glycemic Control & Lipid Profile (HbA1c, LDL, HDL, Cholesterol, Triglycerides)
  4. Renal Function (Urea, BUN, Uric Acid, eGFR, UCR)
  5. Liver Function (ALT, AST)
- Must allow navigation between steps
- Must validate required fields before progression
- Must maintain form state across steps

**FR-3.2: Data Submission**
- Must generate unique UUID for each lab submission
- Must associate lab with current doctor's ID
- Must insert data into Supabase `labs` table
- Must handle submission errors gracefully
- Must show loading state during submission

**FR-3.3: ML Prediction**
- Must send lab data to ML API endpoint
- Must transform frontend field names to API format
- Must handle API failures with error messages
- Must store prediction result in `risk_classification` table
- Must link risk classification to lab via lab_id

**FR-3.4: Audit Trail Creation**
- Must automatically trigger audit log creation on lab insertion
- Must update audit log with risk classification results
- Must store complete lab data snapshot in JSONB format

**FR-3.5: Results Display**
- Must display prediction results after successful submission
- Must show risk classification ("No DR", "Mild DR", "Severe DR")
- Must visualize results with appropriate chart/graph
- Must provide option to return to dashboard
- Must provide option to start new assessment

### 3.4 Audit Logs

**FR-4.1: Log Display**
- Must fetch and display all audit logs for current doctor
- Must show logs in reverse chronological order (newest first)
- Must display for each log:
  - Audit ID
  - Date/time created
  - Doctor name
  - Lab ID
  - Risk classification
  - All lab input values

**FR-4.2: Search & Filter**
- Must provide search functionality across:
  - Doctor names
  - Risk classifications
  - Audit IDs
  - Lab data values
- Must update results in real-time as user types
- Must handle empty search results

**FR-4.3: Data Presentation**
- Must use color coding for risk levels:
  - Low Risk / No DR: Green/Active status
  - Moderate Risk / Mild DR: Yellow/Pending status
  - High Risk / Severe DR: Red/Completed status
- Must show loading state while fetching data
- Must handle database errors gracefully

### 3.5 Diabetic Retinopathy Information

**FR-5.1: Educational Content**
- Must provide comprehensive information about diabetic retinopathy:
  - Definition and overview
  - Stages of progression (Mild, Moderate, Severe, Proliferative)
  - Signs and symptoms
  - Risk factors
  - Prevention strategies
  - Treatment options
- Must use clear, accessible language
- Must include visual indicators and icons

**FR-5.2: Navigation**
- Must be accessible from dashboard
- Must include back navigation to dashboard
- Must include standard header/footer

### 3.6 Common UI Components

**FR-6.1: Header Component**
- Must display DiaSight branding/logo
- Must show current doctor's name
- Must provide logout functionality
- Must be consistent across all authenticated pages

**FR-6.2: Footer Component**
- Must display copyright and legal information
- Must be consistent across all pages

**FR-6.3: Navigation**
- Must support browser back/forward buttons
- Must update URL for all routes
- Must handle invalid routes (redirect to login or 404)

---

## 4. Non-Functional Requirements

### 4.1 Performance

**NFR-1.1: Load Times**
- Initial page load: < 3 seconds on 3G connection
- Dashboard data fetch: < 2 seconds
- Form submission: < 5 seconds (including ML prediction)
- Chart rendering: < 1 second

**NFR-1.2: Scalability**
- Must support at least 100 concurrent users
- Must handle 1000+ lab assessments per doctor
- Database queries must be optimized with appropriate indexes

### 4.2 Security

**NFR-2.1: Data Protection**
- Must use HTTPS for all communications
- Must store passwords securely (Supabase handles hashing)
- Must not expose sensitive credentials in frontend code
- Must use environment variables for API keys
- Must implement Row Level Security (RLS) in Supabase

**NFR-2.2: Access Control**
- Must restrict data access to authorized doctors only
- Must filter all queries by doctor ID
- Must prevent unauthorized access to protected routes
- Must validate all user inputs to prevent injection attacks

**NFR-2.3: Compliance**
- Must maintain audit trails for all assessments (HIPAA/regulatory compliance)
- Must store complete snapshot of all data inputs
- Must track action types (CREATE, UPDATE, DELETE)

### 4.3 Reliability

**NFR-3.1: Availability**
- Target uptime: 99.5%
- Must gracefully handle API failures
- Must provide user feedback for all error states
- Must implement error boundaries for React components

**NFR-3.2: Data Integrity**
- Must use database transactions for related operations
- Must maintain referential integrity (foreign keys)
- Must use database triggers for automated audit logging
- Must validate data types and constraints

### 4.4 Usability

**NFR-4.1: User Experience**
- Must be responsive on desktop, tablet, and mobile devices
- Must provide clear visual feedback for all actions
- Must use consistent design patterns throughout
- Must display loading states during async operations
- Must provide helpful error messages

**NFR-4.2: Accessibility**
- Must support keyboard navigation
- Should follow WCAG 2.1 Level AA guidelines
- Must use semantic HTML elements
- Must provide appropriate ARIA labels

### 4.5 Maintainability

**NFR-5.1: Code Quality**
- Must follow React best practices
- Must use consistent code formatting
- Must include PropTypes or TypeScript for type safety
- Should maintain component reusability

**NFR-5.2: Documentation**
- Must include README with setup instructions
- Must document environment variables
- Should include inline comments for complex logic
- Must maintain SQL schema documentation

---

## 5. User Workflows

### 5.1 Doctor Login Flow
1. User navigates to https://diasight.vercel.app
2. System displays login page
3. User enters email and password
4. System validates credentials against Supabase
5. On success: Store doctor info in localStorage, redirect to dashboard
6. On failure: Display error message, remain on login page

### 5.2 New Assessment Flow
1. Doctor clicks "New Patient Assessment" from dashboard
2. System displays Step 1: Demographics
3. Doctor enters patient demographics (age, sex, duration)
4. Doctor clicks "Next" to proceed to Step 2
5. Doctor enters vital signs data
6. Doctor continues through steps 3-5, entering lab values
7. Doctor reviews all inputs and submits form
8. System:
   - Generates unique lab_id
   - Inserts data into `labs` table
   - Sends data to ML API
   - Receives prediction
   - Inserts prediction into `risk_classification` table
   - Updates `audit_logs` via database trigger
   - Updates audit log with risk classification
9. System displays results with risk classification
10. Doctor can return to dashboard or start new assessment

### 5.3 Audit Log Review Flow
1. Doctor navigates to Audit Logs page
2. System fetches all audit logs for current doctor
3. System joins data from doctors, labs, and risk_classification tables
4. System displays logs in table format, newest first
5. Doctor can:
   - Search/filter logs by any field
   - View complete lab data for each assessment
   - See risk classifications with color coding
6. Doctor can navigate back to dashboard

### 5.4 Dashboard Monitoring Flow
1. Doctor logs in and lands on dashboard
2. System fetches:
   - Total labs count for doctor
   - Today's labs count for doctor
   - Monthly assessment data (last 12 months)
   - Risk distribution data
3. System displays:
   - Stat cards with counts
   - Bar chart of monthly trends
   - Pie chart of risk distribution
4. Doctor can click quick action buttons to:
   - Start new assessment
   - View audit logs
   - Learn about diabetic retinopathy

---

## 6. Data Flow

### 6.1 Assessment Data Flow
```
User Input (Form) 
  → Frontend Validation 
  → Supabase `labs` Table Insert
  → Database Trigger Creates Audit Log
  → ML API Request
  → ML Prediction Response
  → `risk_classification` Table Insert
  → Audit Log Update with Classification
  → Display Results to User
```

### 6.2 Dashboard Data Flow
```
Doctor Login
  → Store Doctor ID in localStorage
  → Fetch Total Labs (filtered by doctor_id)
  → Fetch Today's Labs (filtered by doctor_id + date)
  → Fetch Monthly Data (12 months, filtered by doctor_id)
  → Fetch Risk Distribution (joined query, filtered by doctor_id)
  → Render Charts and Statistics
```

### 6.3 Audit Log Data Flow
```
Audit Logs Page Load
  → Fetch from `audit_logs` Table
  → Join with `doctors` Table (for doctor names)
  → Join with `labs` Table (for lab data)
  → Join with `risk_classification` Table (for risk class)
  → Filter by Current Doctor ID
  → Transform and Display Data
```

---

## 7. API Specifications

### 7.1 ML Prediction API

**Endpoint:** `POST https://diasight-deployment-1.onrender.com/predict`

**Request Headers:**
```
Content-Type: application/json
```

**Request Body:**
```json
{
  "age": 65,
  "sex": 1,
  "sbp": 140,
  "dbp": 90,
  "hbp": 2,
  "duration": 10,
  "hb1ac": 8.5,
  "ldl": 130,
  "hdl": 45,
  "chol": 220,
  "urea": 35,
  "bun": 18,
  "uric": 6.5,
  "egfr": 75,
  "trig": 180,
  "ucr": 100,
  "alt": 35,
  "ast": 40
}
```

**Response:**
```json
{
  "prediction": "Mild DR"
}
```

**Possible Prediction Values:**
- "No DR" - No diabetic retinopathy detected
- "Mild DR" - Mild diabetic retinopathy
- "Severe DR" - Severe diabetic retinopathy

**Error Handling:**
- Network failures: Display user-friendly error message
- API errors: Capture and log, notify user
- Timeout: 30 second timeout, then fail gracefully

---

## 8. UI/UX Requirements

### 8.1 Design System

**Color Palette:**
- Primary: Medical blue tones
- Success/Low Risk: Green (#4ade80 or similar)
- Warning/Moderate Risk: Yellow/Amber
- Danger/High Risk: Red
- Neutral: Grays for backgrounds and text

**Typography:**
- Should use clear, readable fonts
- Hierarchy: Clear distinction between headings and body text

**Components:**
- Buttons: Clear call-to-action styling
- Forms: Well-spaced, labeled inputs with validation feedback
- Cards: Consistent spacing and shadows for dashboard stats
- Tables: Striped or bordered for audit logs
- Charts: Clear legends, axis labels, and tooltips

### 8.2 Responsive Design

**Breakpoints:**
- Mobile: < 768px
- Tablet: 768px - 1024px
- Desktop: > 1024px

**Mobile Considerations:**
- Stack form fields vertically
- Collapsible navigation
- Touch-friendly button sizes (min 44x44px)
- Scrollable tables with horizontal overflow

### 8.3 Loading States

Must provide visual feedback for:
- Initial page load
- Data fetching (dashboard stats, charts, audit logs)
- Form submission
- ML prediction request
- Login authentication

Use spinners, skeleton screens, or progress indicators.

### 8.4 Error States

Must display clear error messages for:
- Authentication failures
- Network errors
- API failures
- Form validation errors
- Database errors

Include:
- What went wrong
- Why it happened (if known)
- How to fix it or next steps

---

## 9. Development & Deployment

### 9.1 Environment Setup

**Required Environment Variables:**
```
REACT_APP_SUPABASE_URL=<Supabase project URL>
REACT_APP_SUPABASE_KEY=<Supabase anon/public key>
```

**Development Setup:**
```bash
# Install dependencies
npm install

# Start development server
npm start

# Build for production
npm build

# Run tests
npm test
```

### 9.2 Deployment

**Platform:** Vercel  
**Production URL:** https://diasight.vercel.app

**Deployment Steps:**
1. Connect GitHub repository to Vercel
2. Configure environment variables in Vercel dashboard
3. Deploy from main/master branch
4. Automatic deployments on push to main branch

### 9.3 Testing Strategy

**Unit Tests:**
- Component rendering tests
- Form validation logic
- Data transformation utilities
- Chart data formatting

**Integration Tests:**
- Login flow
- Assessment submission flow
- Dashboard data fetching
- Audit log filtering

**Manual Testing:**
- Cross-browser compatibility (Chrome, Firefox, Safari, Edge)
- Mobile responsiveness
- Accessibility with screen readers
- End-to-end user workflows

---

## 10. Database Triggers & Functions

### 10.1 Audit Log Trigger

**Function:** `create_audit_log()`  
**Trigger:** `trigger_create_audit_log`  
**Event:** AFTER INSERT ON `labs`

**Purpose:** Automatically create an audit log entry whenever a new lab assessment is inserted.

**Behavior:**
1. Inserts a new row into `audit_logs` table
2. Populates: doctor_id, lab_id, all_lab_inputs (as JSONB)
3. Sets risk_classification_id to NULL initially
4. Sets risk_class to "Pending Classification"
5. Sets action_type to "CREATE"

### 10.2 Indexes

**Performance Optimization:**
```sql
CREATE INDEX idx_audit_logs_doctor_id ON audit_logs(doctor_id);
CREATE INDEX idx_audit_logs_lab_id ON audit_logs(lab_id);
CREATE INDEX idx_audit_logs_created_at ON audit_logs(created_at);
```

---

## 11. Future Enhancements

### 11.1 Short-term (3-6 months)
- Export audit logs to CSV/PDF
- Advanced filtering and date range selection
- Patient management (add patient records, link to assessments)
- Email notifications for high-risk assessments
- Dashboard customization options

### 11.2 Medium-term (6-12 months)
- Multi-language support (internationalization)
- Role-based access control (Admin, Doctor, Nurse, etc.)
- Batch assessment uploads via CSV
- Integration with Electronic Health Records (EHR) systems
- Mobile app (React Native)

### 11.3 Long-term (12+ months)
- Advanced analytics and reporting
- Predictive trends over time for individual patients
- Integration with retinal imaging for combined assessment
- Telemedicine integration
- AI model versioning and A/B testing
- Real-time collaboration features

---

## 12. Risks & Mitigations

### 12.1 Technical Risks

**Risk:** ML API downtime or slow response  
**Impact:** Assessments cannot be completed  
**Mitigation:**
- Implement retry logic with exponential backoff
- Display clear error messages to users
- Consider caching predictions for common scenarios
- Monitor API uptime and performance

**Risk:** Database performance degradation with large datasets  
**Impact:** Slow dashboard and audit log loading  
**Mitigation:**
- Implement pagination for audit logs
- Use database indexes on frequently queried fields
- Implement data archiving strategy for old records
- Monitor query performance

**Risk:** Security vulnerabilities  
**Impact:** Data breach, unauthorized access  
**Mitigation:**
- Regular security audits
- Keep dependencies up to date
- Implement Row Level Security in Supabase
- Use environment variables for secrets
- Regular penetration testing

### 12.2 Operational Risks

**Risk:** Incorrect predictions leading to clinical decisions  
**Impact:** Patient harm, legal liability  
**Mitigation:**
- Clear disclaimers that tool is for screening, not diagnosis
- Require physician review of all results
- Track prediction accuracy and model performance
- Version control for ML models
- Regular model validation against ground truth data

**Risk:** Data loss  
**Impact:** Loss of historical assessment records  
**Mitigation:**
- Automated database backups (Supabase handles this)
- Point-in-time recovery capability
- Regular backup testing
- Data export functionality

---

## 13. Success Criteria

### 13.1 Launch Criteria
- [ ] All core features implemented and tested
- [ ] Security audit completed
- [ ] ML API integration verified
- [ ] Database schema deployed and tested
- [ ] User acceptance testing completed
- [ ] Production environment configured
- [ ] Monitoring and alerting set up

### 13.2 Post-Launch Metrics (Month 1)
- At least 10 active doctors
- 100+ assessments completed
- < 5% error rate on submissions
- 99%+ uptime
- Positive user feedback (>4/5 rating)

### 13.3 Long-term Success Metrics
- Improved early detection rates for diabetic retinopathy
- Reduction in time-to-assessment compared to manual processes
- High user satisfaction and adoption rates
- Measurable clinical impact (if measurable)

---

## 14. Dependencies

### 14.1 External Services
- **Supabase:** Database and authentication
- **ML API:** Risk prediction service (diasight-deployment-1.onrender.com)
- **Vercel:** Hosting and deployment
- **GitHub:** Version control and CI/CD

### 14.2 Required Resources
- Access to Supabase project
- API credentials for ML service
- Vercel account with deployment access
- Domain name (if using custom domain)

---

## 15. Glossary

| Term | Definition |
|------|------------|
| **DR** | Diabetic Retinopathy - eye disease caused by diabetes |
| **HbA1c** | Hemoglobin A1c - measure of average blood glucose over 2-3 months |
| **LDL** | Low-Density Lipoprotein - "bad" cholesterol |
| **HDL** | High-Density Lipoprotein - "good" cholesterol |
| **eGFR** | Estimated Glomerular Filtration Rate - kidney function measure |
| **BUN** | Blood Urea Nitrogen - kidney function indicator |
| **ALT** | Alanine Aminotransferase - liver enzyme |
| **AST** | Aspartate Aminotransferase - liver enzyme |
| **SBP/DBP** | Systolic/Diastolic Blood Pressure |
| **UCR** | Urine Creatinine Ratio |
| **Audit Log** | Record of all system actions for compliance |
| **RLS** | Row Level Security - database security feature |

---

## 16. Appendix

### 16.1 Reference Links
- Production Site: https://diasight.vercel.app
- ML Deployment: https://github.com/yongNotgio/DiaSight-Deployment
- Frontend Repository: https://github.com/yongNotgio/AIHackathon2025_DiaSight_DiaSight-frontend

### 16.2 Contact Information
- **Product Owner:** [To be filled]
- **Development Team:** [To be filled]
- **Support:** [To be filled]

### 16.3 Document Version History
| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | Feb 2026 | AI Development Team | Initial PRD creation |

---

## 17. Conclusion

This PRD provides a comprehensive blueprint for replicating the DiaSight platform. The system combines modern web technologies with machine learning to deliver a practical solution for diabetic retinopathy risk assessment. By following these requirements, a development team can recreate a functionally equivalent system that serves healthcare providers in making data-driven decisions for patient care.

The platform prioritizes:
- **Clinical Utility:** Clear, actionable risk assessments
- **Data Integrity:** Comprehensive audit trails and validation
- **User Experience:** Intuitive workflows for busy healthcare providers
- **Security & Compliance:** Protected patient data with proper access controls
- **Scalability:** Architecture that can grow with user base and feature set

Implementation should follow an iterative approach, starting with core features (authentication, assessments, basic dashboard) and progressively adding advanced features (detailed analytics, enhanced reporting, integrations).
