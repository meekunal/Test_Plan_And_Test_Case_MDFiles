# TheTestingAcademy

Created by Pramod Dutta — Test Cases (VWO – Digital Experience Optimization Platform)

TheTestingAcademy.com

---

## Test Case Template for Project

| Field | Value |
|---|---|
| **Project Name** | VWO – Digital Experience Optimization Platform |
| **Module Name** | Experimentation & Testing, Behavioral Insights, Personalization, Workflow Management, Integrations, Security, Performance |
| **Created By** | Not specified in PRD |
| **Created Date** | Not specified in PRD |
| **Peer Review By** | Not specified in PRD |
| **Peer Reviewed Date** | Not specified in PRD |

---

## Test Scenarios Overview

| Test Scenario TID | Test Scenario Description | Priority | No. of Test Cases | Linked Document |
|---|---|---|---|---|
| TS-EXP-01 | A/B Testing — Create and execute A/B experiments with variations | P0 | 12 | PRD FR1, FR2, FR3, FR5, FR6 |
| TS-EXP-02 | Split URL Testing — Create and execute split URL experiments | P0 | 6 | PRD FR1, FR2 |
| TS-EXP-03 | Multivariate Testing — Create and execute multivariate experiments | P0 | 6 | PRD FR1, FR2 |
| TS-EXP-04 | SmartStats Bayesian Engine — Statistical validation of experiment results | P0 | 6 | PRD FR2 |
| TS-EXP-05 | Visual & Code Editor — WYSIWYG and developer-level experiment setup | P0 | 8 | PRD FR3 |
| TS-EXP-06 | Audience Targeting — Behavior and attribute-based segmentation | P1 | 8 | PRD FR5 |
| TS-EXP-07 | Real-time Reporting & Dashboards — Experiment analytics | P0 | 6 | PRD FR6 |
| TS-INS-01 | Heatmaps — Click, scroll, and focus heatmap generation | P0 | 8 | PRD FR4 |
| TS-INS-02 | Session Recordings — User session capture and playback | P0 | 6 | PRD FR4 |
| TS-INS-03 | On-Page Surveys & Feedback — Survey creation and response collection | P1 | 6 | PRD FR4 |
| TS-INS-04 | Funnel Analytics — Drop-off point identification | P1 | 6 | PRD FR4 |
| TS-PER-01 | Personalization Engine — User segmentation and tailored experiences | P1 | 8 | PRD FR7 |
| TS-WRK-01 | Program & Workflow Management — Planning and collaboration | P2 | 6 | PRD FR9 |
| TS-INT-01 | Integration Connectors — Third-party platform integration | P1 | 10 | PRD FR8 |
| TS-SEC-01 | Security — 2FA, RBAC, and activity logs | P0 | 8 | NFR – Security |
| TS-PRF-01 | Performance — Response time and load handling | P0 | 6 | NFR – Performance, Scalability |
| TS-CMP-01 | Data Privacy — GDPR, CCPA compliance | P0 | 6 | NFR – Data Privacy |
| TS-RLB-01 | Reliability — Platform uptime and stability | P1 | 4 | NFR – Reliability |
| TS-REG-01 | Regression — End-to-end regression coverage | P1 | 10 | PRD FR1–FR9, All NFRs |

---

## Detailed Test Cases

### Module: Experimentation & Testing

#### TS-EXP-01: A/B Testing — Create and execute A/B experiments with variations

| TID | TestCase Description | PreCondition | TestSteps | Expected Result | Actual Result | Steps to Execute | Expected Result | Actual Result | Status | Executed QA Name | Misc (Comments) | Priority | Is Automated |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| TC-EXP-01-001 | Verify that user can define a hypothesis and target metrics for an A/B test | User is logged in and has access to Experimentation module | 1. Navigate to Experimentation module. 2. Click "Create New Test". 3. Select "A/B Test". 4. Enter a hypothesis. 5. Define target metrics aligned with business KPIs. 6. Save the experiment. | Hypothesis and target metrics are saved successfully. Experiment is created in draft state. | | 1. Login to VWO platform at https://app.vwo.com/. 2. Navigate to Experimentation module. 3. Click "Create New Test" button. 4. Select A/B Test option. 5. Enter hypothesis in the provided field. 6. Define at least one target metric. 7. Click Save. | Experiment is created with hypothesis and metrics saved. Experiment status is "Draft". | | | | P0 | No |
| TC-EXP-01-002 | Verify that user can create an A/B test with multiple variations | User has created a draft A/B test | 1. Open the draft A/B test. 2. Navigate to Variations section. 3. Add Variation A (control). 4. Add Variation B. 5. Add Variation C. 6. Save variations. | Multiple variations (A, B, C) are created and saved successfully under the same experiment. | | 1. Open the existing draft A/B test. 2. Go to Variations tab. 3. Click "Add Variation" to create Variation A (control). 4. Click "Add Variation" to create Variation B. 5. Click "Add Variation" to create Variation C. 6. Click Save. | All three variations are listed and saved under the experiment. | | | | P0 | No |
| TC-EXP-01-003 | Verify that user can configure audience targeting parameters for an A/B test | User has created an A/B test with variations | 1. Open the A/B test. 2. Navigate to Audience section. 3. Select targeting criteria based on behaviors. 4. Select targeting criteria based on attributes. 5. Save audience configuration. | Audience targeting is configured with selected behavior and attribute criteria. | | 1. Open the A/B test. 2. Go to Audience tab. 3. Add a behavior-based condition (e.g., pages visited). 4. Add an attribute-based condition (e.g., device type). 5. Click Save. | Audience segment parameters are saved and applied. | | | | P1 | No |
| TC-EXP-01-004 | Verify that user can configure custom goals and metrics for an A/B test | User has created an A/B test | 1. Open the A/B test. 2. Navigate to Goals section. 3. Add a custom goal. 4. Define success metric. 5. Save goals configuration. | Custom goals and success metrics are configured and saved. | | 1. Open the A/B test. 2. Go to Goals tab. 3. Click "Add Custom Goal". 4. Enter goal name and select metric type. 5. Click Save. | Custom goal is added and visible in the goals list. | | | | P0 | No |
| TC-EXP-01-005 | Verify that SmartStats engine provides statistically validated results for A/B test | A/B test has been running and accumulated sufficient data | 1. Open the running/completed A/B test. 2. Navigate to Results section. 3. Review SmartStats analysis. 4. Verify Bayesian-powered statistical validation. 5. Check actionable report generation. | SmartStats engine displays Bayesian analysis results with statistical validation. Actionable reports are generated. | | 1. Login and navigate to the A/B test results page. 2. Locate the SmartStats analysis section. 3. Review the reported confidence level and statistical significance. 4. Check if a winner is declared or recommendations are provided. 5. Verify report export options. | Results show Bayesian analysis with clear winner declaration or recommendation. Report is downloadable. | | | | P0 | No |
| TC-EXP-01-006 | Verify that user can preview experiment variations across devices and browsers | User has created an A/B test with variations | 1. Open the A/B test. 2. Navigate to Preview section. 3. Select desktop view and preview Variation A. 4. Select mobile view and preview Variation A. 5. Select tablet view and preview Variation A. 6. Repeat for all variations. | Experiment variations render correctly across all selected device and browser previews. | | 1. Open the A/B test. 2. Click "Preview" button. 3. In the preview modal, switch between desktop, tablet, and mobile views. 4. Verify Variation A renders correctly. 5. Switch to Variation B and repeat. 6. Verify Variation B renders correctly. | All variations display correctly across desktop, tablet, and mobile viewports. | | | | P0 | No |
| TC-EXP-01-007 | Verify that user can schedule A/B test start and end dates | User has created a draft A/B test | 1. Open the draft A/B test. 2. Navigate to Schedule section. 3. Set a future start date and time. 4. Set an end date and time. 5. Save the schedule. | Experiment is scheduled with specified start and end dates. | | 1. Open the draft A/B test. 2. Go to Schedule settings. 3. Enable scheduling. 4. Select start date/time. 5. Select end date/time. 6. Click Save. | Schedule is saved. Experiment is set to auto-start and auto-end at the specified times. | | | | P1 | No |
| TC-EXP-01-008 | Verify that user can launch an A/B test successfully | User has completed all configurations for the A/B test | 1. Review all experiment configurations. 2. Click "Launch" button. 3. Confirm launch. 4. Verify experiment status changes to "Running". | Experiment status changes from "Draft" to "Running". Experiment starts collecting data. | | 1. Open the fully configured A/B test. 2. Click "Launch" button. 3. Confirm the launch dialog. 4. Check experiment status indicator. | Experiment status changes to "Running". Data collection starts immediately. | | | | P0 | No |
| TC-EXP-01-009 | Verify integration with analytics tools for extended insights (Google Analytics, Mixpanel) | A/B test is running or completed | 1. Navigate to Integrations settings. 2. Connect Google Analytics. 3. Connect Mixpanel. 4. Verify data synchronization. 5. Check extended insights in reports. | A/B test results and analytics data are synchronized with Google Analytics and Mixpanel. | | 1. Go to Integrations section. 2. Select Google Analytics from the list. 3. Authorize and connect the account. 4. Repeat for Mixpanel. 5. Run the A/B test and verify data appears in the connected analytics platforms. | Data appears in both Google Analytics and Mixpanel dashboards for the connected experiment. | | | | P1 | No |
| TC-EXP-01-010 | Verify A/B test creation with empty hypothesis — Negative | User is logged in | 1. Navigate to create A/B test. 2. Leave hypothesis field empty. 3. Attempt to save. | Error message is displayed indicating hypothesis is required. Experiment is not created. | | 1. Click "Create New Test" → A/B Test. 2. Leave hypothesis blank. 3. Click Save. | Validation error message appears: "Hypothesis is required." Experiment is not created. | | | | P1 | No |
| TC-EXP-01-011 | Verify A/B test creation with invalid metric configuration — Negative | User is logged in | 1. Create A/B test. 2. Enter a valid hypothesis. 3. Configure a metric with invalid parameters (e.g., negative conversion value). 4. Attempt to save. | Error message is displayed for invalid metric parameters. Experiment is not saved. | | 1. Create new A/B test with valid hypothesis. 2. Add a custom goal. 3. Enter invalid values (e.g., negative number for conversion target). 4. Click Save. | Validation error message appears for the invalid metric value. Experiment remains in draft without saving. | | | | P1 | No |
| TC-EXP-01-012 | Verify that user can stop/cancel a running A/B test | A/B test is in "Running" status | 1. Open the running A/B test. 2. Click "Stop" or "Cancel" button. 3. Confirm the action. 4. Verify experiment status changes. | Experiment status changes from "Running" to "Stopped" or "Cancelled". Data collected up to stop point is preserved. | | 1. Navigate to a running A/B test. 2. Click "Stop Experiment". 3. Confirm the stop dialog. 4. Check experiment status. 5. Verify results up to stop point are accessible. | Experiment status shows "Stopped". Results data up to stop time is available for review. | | | | P0 | No |

#### TS-EXP-02: Split URL Testing — Create and execute split URL experiments

| TID | TestCase Description | PreCondition | TestSteps | Expected Result | Actual Result | Steps to Execute | Expected Result | Actual Result | Status | Executed QA Name | Misc (Comments) | Priority | Is Automated |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| TC-EXP-02-001 | Verify that user can create a Split URL test with multiple URL variations | User is logged in and has access to Experimentation module | 1. Navigate to Experimentation module. 2. Click "Create New Test". 3. Select "Split URL Testing". 4. Enter the control URL. 5. Enter the variation URL. 6. Save the experiment. | Split URL test is created with control and variation URLs saved successfully. | | 1. Login to VWO. 2. Go to Experimentation module. 3. Click "Create New Test" → Split URL Testing. 4. Enter original URL as control. 5. Enter variation URL. 6. Click Save. | Split URL test is created in draft state with both URLs listed. | | | | P0 | No |
| TC-EXP-02-002 | Verify target metric configuration for Split URL test | Split URL test is created | 1. Open the Split URL test. 2. Navigate to Goals section. 3. Define target metrics. 4. Save configuration. | Target metrics are configured and saved for the Split URL test. | | 1. Open the Split URL test. 2. Go to Goals tab. 3. Add target metric (e.g., conversion rate). 4. Click Save. | Target metric is configured and appears in the test settings. | | | | P0 | No |
| TC-EXP-02-003 | Verify SmartStats analysis for Split URL test results | Split URL test has completed with sufficient data | 1. Open the completed Split URL test. 2. Navigate to Results section. 3. Review SmartStats analysis. 4. Verify winner declaration. | SmartStats displays statistically validated results with winner or recommendation. | | 1. Open completed Split URL test. 2. Go to Results. 3. Review Bayesian analysis output. 4. Check for winner declaration. | Results page displays SmartStats analysis and declares a winning URL variation or provides recommendation. | | | | P0 | No |
| TC-EXP-02-004 | Verify audience targeting for Split URL test | Split URL test is created | 1. Open the Split URL test. 2. Navigate to Audience section. 3. Apply behavior-based targeting. 4. Save. | Audience targeting is applied to the Split URL test. | | 1. Open the Split URL test. 2. Go to Audience section. 3. Select segmentation criteria. 4. Click Save. | Audience segment is saved and associated with the Split URL test. | | | | P1 | No |

#### TS-EXP-03: Multivariate Testing — Create and execute multivariate experiments

| TID | TestCase Description | PreCondition | TestSteps | Expected Result | Actual Result | Steps to Execute | Expected Result | Actual Result | Status | Executed QA Name | Misc (Comments) | Priority | Is Automated |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| TC-EXP-03-001 | Verify that user can create a Multivariate test with multiple variable combinations | User is logged in | 1. Navigate to Experimentation module. 2. Click "Create New Test". 3. Select "Multivariate Testing". 4. Define variables and their combinations. 5. Save experiment. | Multivariate test is created with multiple variable combinations saved. | | 1. Login. 2. Create New Test → Multivariate Testing. 3. Add at least two variables with multiple values each. 4. Verify combinations are auto-generated. 5. Click Save. | Multivariate test is created in draft state with all variable combinations listed. | | | | P0 | No |
| TC-EXP-03-002 | Verify SmartStats analysis for Multivariate test | Multivariate test has completed | 1. Open completed Multivariate test. 2. Navigate to Results section. 3. Review SmartStats analysis for all combinations. | SmartStats provides analysis for all variable combinations and declares winning combination. | | 1. Open the multivariate test results. 2. Review performance data for each combination. 3. Verify SmartStats declares best-performing combination. | All combinations have statistical analysis displayed. Winning combination is identified. | | | | P0 | No |

#### TS-EXP-04: SmartStats Bayesian Engine — Statistical validation

| TID | TestCase Description | PreCondition | TestSteps | Expected Result | Actual Result | Steps to Execute | Expected Result | Actual Result | Status | Executed QA Name | Misc (Comments) | Priority | Is Automated |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| TC-EXP-04-001 | Verify that SmartStats provides Bayesian analysis for all experiment types | A/B, Split URL, and Multivariate tests have results data | 1. Open an A/B test with results. 2. Open a Split URL test with results. 3. Open a Multivariate test with results. 4. Verify SmartStats output for each. | All three experiment types show Bayesian-powered SmartStats analysis. | | 1. Navigate to results of each experiment type. 2. Verify that the results section uses SmartStats. 3. Check for Bayesian confidence levels and statistical significance indicators. | Each experiment type displays SmartStats analysis with Bayesian methodology. | | | | P0 | No |
| TC-EXP-04-002 | Verify that actionable reports are generated from SmartStats results | Experiment has SmartStats results | 1. Navigate to Results section. 2. Click "Generate Report". 3. Verify report contains actionable insights. 4. Export report. | Actionable report with SmartStats insights is generated and exportable. | | 1. Open experiment results. 2. Click "Generate Report". 3. Review report content for recommendations and statistical data. 4. Export as PDF/CSV. | Report contains statistical analysis and actionable recommendations. Export is successful. | | | | P0 | No |

#### TS-EXP-05: Visual & Code Editor — WYSIWYG and developer-level setup

| TID | TestCase Description | PreCondition | TestSteps | Expected Result | Actual Result | Steps to Execute | Expected Result | Actual Result | Status | Executed QA Name | Misc (Comments) | Priority | Is Automated |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| TC-EXP-05-001 | Verify that Visual Editor (WYSIWYG) allows drag-and-drop modification of page elements | User has created an experiment with variations | 1. Open an experiment. 2. Select a variation. 3. Click "Edit with Visual Editor". 4. Drag and drop a page element. 5. Save changes. | Page element is modified in the WYSIWYG editor and changes are saved to the variation. | | 1. Login. 2. Open experiment → select a variation. 3. Launch Visual Editor. 4. Select an element on the page. 5. Modify its position via drag-and-drop. 6. Click Save. | Element position is updated in the variation preview. Changes are saved. | | | | P0 | No |
| TC-EXP-05-002 | Verify that Visual Editor allows text and style changes without engineering dependency | User has an experiment with variations | 1. Open experiment in Visual Editor. 2. Select text element and change content. 3. Change font style and color. 4. Save changes. | Text and style modifications are applied and saved without requiring code changes. | | 1. Launch Visual Editor for a variation. 2. Click on a text element. 3. Edit the text content. 4. Change font size and color from the toolbar. 5. Save. | Text and style changes are visible in the preview and persist after save. | | | | P0 | No |
| TC-EXP-05-003 | Verify that Code Editor allows developer-level experiment configuration | User has an experiment with variations | 1. Open an experiment. 2. Select a variation. 3. Click "Edit with Code Editor". 4. Enter custom CSS/JS. 5. Save changes. | Custom code changes are applied to the variation and saved successfully. | | 1. Open experiment → select variation. 2. Launch Code Editor. 3. Add custom CSS. 4. Add custom JavaScript. 5. Click Save. | Custom CSS/JS changes are saved and applied to the variation preview. | | | | P0 | No |
| TC-EXP-05-004 | Verify cross-device and cross-browser preview in Visual Editor | User has edited a variation | 1. Open a variation in Visual Editor. 2. Click cross-device preview. 3. Toggle between desktop, tablet, and mobile views. 4. Verify changes render on each. | Changes made in Visual Editor render correctly on all device and browser previews. | | 1. Launch Visual Editor for an edited variation. 2. Click "Preview" button. 3. Switch viewport sizes. 4. Verify all changes are visible and layout is correct. | All element modifications are visible and render correctly across desktop, tablet, and mobile viewports. | | | | P0 | No |

#### TS-EXP-06: Audience Targeting — Behavior and attribute-based segmentation

| TID | TestCase Description | PreCondition | TestSteps | Expected Result | Actual Result | Steps to Execute | Expected Result | Actual Result | Status | Executed QA Name | Misc (Comments) | Priority | Is Automated |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| TC-EXP-06-001 | Verify that user can create audience segments based on user behaviors | User is creating/editing an experiment | 1. Open an experiment. 2. Navigate to Audience section. 3. Add a behavior-based condition. 4. Save the segment. | Audience segment with behavior-based conditions is created and saved. | | 1. Open an experiment → Audience section. 2. Click "Add Condition". 3. Select behavior criterion (e.g., pages visited, time on site). 4. Configure values. 5. Click Save. | Behavior-based audience condition is saved and applied to the experiment. | | | | P1 | No |
| TC-EXP-06-002 | Verify that user can create audience segments based on user attributes | User is creating/editing an experiment | 1. Open an experiment. 2. Navigate to Audience section. 3. Add an attribute-based condition. 4. Save the segment. | Audience segment with attribute-based conditions is created and saved. | | 1. Open experiment → Audience section. 2. Click "Add Condition". 3. Select attribute (e.g., device type, location, browser). 4. Configure values. 5. Click Save. | Attribute-based audience condition is saved and applied to the experiment. | | | | P1 | No |
| TC-EXP-06-003 | Verify that multiple audience conditions can be combined | User is creating audience segment | 1. Add first audience condition. 2. Add second audience condition. 3. Set condition operator (AND/OR). 4. Save segment. | Multiple audience conditions are combined using AND/OR logic and saved. | | 1. Add behavior condition. 2. Add attribute condition. 3. Select "AND" or "OR" operator. 4. Click Save. | Both conditions are saved with the selected logical operator. | | | | P1 | No |

#### TS-EXP-07: Real-time Reporting & Dashboards — Experiment analytics

| TID | TestCase Description | PreCondition | TestSteps | Expected Result | Actual Result | Steps to Execute | Expected Result | Actual Result | Status | Executed QA Name | Misc (Comments) | Priority | Is Automated |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| TC-EXP-07-001 | Verify that experiment dashboard displays real-time data | Experiments are running | 1. Navigate to Experimentation dashboard. 2. Review the overview section. 3. Verify data is displayed in real-time. 4. Cross-check data freshness. | Dashboard displays real-time data for all running experiments with current metrics. | | 1. Login to VWO. 2. Navigate to the main experiment dashboard. 3. Observe visitors, conversions, and conversion rate metrics. 4. Note the data timestamp or refresh indicator. | Dashboard shows up-to-date metrics for running experiments. Data reflects recent visitor activity. | | | | P0 | No |
| TC-EXP-07-002 | Verify that report export functionality works correctly | Experiment results are available | 1. Open experiment results. 2. Click "Export" or "Download Report". 3. Select export format. 4. Download the report. 5. Verify downloaded file content. | Report is exported in the selected format with correct data. | | 1. Navigate to experiment results page. 2. Click Export button. 3. Select PDF or CSV format. 4. Download. 5. Open the file and verify data accuracy. | File is downloaded successfully. Contents match the on-screen report data. | | | | P0 | No |

---

### Module: Behavioral Insights

#### TS-INS-01: Heatmaps — Click, scroll, and focus heatmap generation

| TID | TestCase Description | PreCondition | TestSteps | Expected Result | Actual Result | Steps to Execute | Expected Result | Actual Result | Status | Executed QA Name | Misc (Comments) | Priority | Is Automated |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| TC-INS-01-001 | Verify that user can generate a click heatmap for a target page | User has access to Insights module and the page is tracked | 1. Navigate to Insights module. 2. Select "Heatmaps". 3. Choose a target page. 4. Select "Click" heatmap type. 5. Generate the heatmap. | Click heatmap is generated and displays visual representation of click activity on the page. | | 1. Login to VWO. 2. Go to Insights module. 3. Click on Heatmaps. 4. Select a page URL from the list. 5. Set heatmap type to "Click". 6. Click Generate. | Heatmap loads and shows color-coded overlay of click distribution on the page. | | | | P0 | No |
| TC-INS-01-002 | Verify that user can generate a scroll heatmap for a target page | User has access to Insights module | 1. Navigate to Heatmaps. 2. Select a target page. 3. Select "Scroll" heatmap type. 4. Generate the heatmap. | Scroll heatmap is generated showing how far users scroll on the page. | | 1. Go to Heatmaps section. 2. Select page URL. 3. Set type to "Scroll". 4. Click Generate. | Scroll heatmap displays the percentage of users who scroll to each section of the page. | | | | P0 | No |
| TC-INS-01-003 | Verify that user can generate a focus heatmap for a target page | User has access to Insights module | 1. Navigate to Heatmaps. 2. Select a target page. 3. Select "Focus" heatmap type. 4. Generate the heatmap. | Focus heatmap is generated showing where users focus attention on the page. | | 1. Go to Heatmaps. 2. Select page URL. 3. Set type to "Focus". 4. Click Generate. | Focus heatmap displays visual representation of user attention areas on the page. | | | | P0 | No |
| TC-INS-01-004 | Verify heatmap data accuracy by cross-referencing with page analytics | Heatmap has been generated for a page | 1. Generate click heatmap for page. 2. Cross-reference click data with analytics tool data for the same page and time period. 3. Compare results. | Heatmap data aligns with analytics data for the same page and metrics. | | 1. Generate click heatmap for a specific page. 2. Open Google Analytics or integrated analytics tool. 3. Compare click data from both sources for the same period. | Data from heatmap and analytics tool show consistent patterns and metrics. | | | | P1 | No |

#### TS-INS-02: Session Recordings — User session capture and playback

| TID | TestCase Description | PreCondition | TestSteps | Expected Result | Actual Result | Steps to Execute | Expected Result | Actual Result | Status | Executed QA Name | Misc (Comments) | Priority | Is Automated |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| TC-INS-02-001 | Verify that user session recordings are captured for tracked pages | Insights module is configured with tracking code on the website | 1. Navigate to Insights module. 2. Select "Session Recordings". 3. View the list of captured sessions. 4. Select a session recording. | Session recordings are captured and listed. User can browse available sessions. | | 1. Login to VWO. 2. Go to Insights → Session Recordings. 3. Check the recording list for captured sessions. 4. Verify session metadata (time, page, duration) is displayed. | List of captured session recordings is displayed with metadata. | | | | P0 | No |
| TC-INS-02-002 | Verify that session recording playback functions correctly | A session recording is available | 1. Select a session recording. 2. Click "Play". 3. Observe replay of user actions. 4. Use playback controls (pause, fast-forward, rewind). | Session recording plays back user actions with working playback controls. | | 1. Select a session recording from the list. 2. Click the Play button. 3. Observe the replay. 4. Use pause, fast-forward, and rewind controls. | Recording plays seamlessly. All controls function correctly. User actions are accurately replayed. | | | | P0 | No |

#### TS-INS-03: On-Page Surveys & Feedback — Survey creation and response collection

| TID | TestCase Description | PreCondition | TestSteps | Expected Result | Actual Result | Steps to Execute | Expected Result | Actual Result | Status | Executed QA Name | Misc (Comments) | Priority | Is Automated |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| TC-INS-03-001 | Verify that user can create an on-page survey | User has access to Insights module | 1. Navigate to Insights module. 2. Select "Surveys". 3. Click "Create Survey". 4. Enter survey question and options. 5. Configure targeting page. 6. Publish the survey. | On-page survey is created and published successfully. | | 1. Go to Insights → Surveys. 2. Click Create Survey. 3. Enter survey title and question. 4. Add response options. 5. Select the page where survey should appear. 6. Click Publish. | Survey is created and appears on the targeted page. | | | | P1 | No |
| TC-INS-03-002 | Verify that survey responses are collected and displayed in reports | Survey is published and receiving responses | 1. Navigate to the published survey. 2. View response data. 3. Verify response count. 4. Review individual responses. | Survey responses are collected and displayed with counts and details. | | 1. Go to Surveys section. 2. Select the published survey. 3. View the Responses tab. 4. Review collected responses. | Responses are listed with counts, timestamps, and individual response details. | | | | P1 | No |

#### TS-INS-04: Funnel Analytics — Drop-off point identification

| TID | TestCase Description | PreCondition | TestSteps | Expected Result | Actual Result | Steps to Execute | Expected Result | Actual Result | Status | Executed QA Name | Misc (Comments) | Priority | Is Automated |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| TC-INS-04-001 | Verify that user can create a conversion funnel | User has access to Insights module | 1. Navigate to Insights module. 2. Select "Funnels". 3. Click "Create Funnel". 4. Define funnel steps (pages). 5. Save the funnel. | Funnel is created with defined steps saved. | | 1. Go to Insights → Funnels. 2. Click Create Funnel. 3. Enter funnel name. 4. Add steps by selecting page URLs in sequence. 5. Click Save. | Funnel is created and listed in the funnels section with defined steps. | | | | P1 | No |
| TC-INS-04-002 | Verify that funnel analysis identifies drop-off points | Funnel has collected data | 1. Open the funnel. 2. View the funnel visualization. 3. Identify drop-off rates between steps. 4. Review exit points. | Funnel visualization displays user progression and drop-off rates between each step. | | 1. Open the saved funnel. 2. View the funnel chart. 3. Check the conversion percentage between each step. 4. Note the steps with highest drop-off. | Funnel visualization shows user counts and percentages at each step. Drop-off points are clearly identified. | | | | P1 | No |

---

### Module: Personalization

#### TS-PER-01: Personalization Engine — User segmentation and tailored experiences

| TID | TestCase Description | PreCondition | TestSteps | Expected Result | Actual Result | Steps to Execute | Expected Result | Actual Result | Status | Executed QA Name | Misc (Comments) | Priority | Is Automated |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| TC-PER-01-001 | Verify that user can create audience segments based on geography | User has access to Personalize module | 1. Navigate to Personalize module. 2. Click "Create Segment". 3. Select geographic criteria (country, city, region). 4. Save the segment. | Geographic audience segment is created and saved. | | 1. Login to VWO. 2. Go to Personalize module. 3. Click Create Segment. 4. Select geographic conditions. 5. Configure values. 6. Click Save. | Segment is created with geographic conditions applied. | | | | P1 | No |
| TC-PER-01-002 | Verify that user can create audience segments based on behavior | User has access to Personalize module | 1. Navigate to Personalize module. 2. Click "Create Segment". 3. Select behavioral criteria (pages visited, past purchases). 4. Save the segment. | Behavioral audience segment is created and saved. | | 1. Go to Personalize. 2. Create Segment. 3. Select behavioral conditions. 4. Configure values. 5. Save. | Behavioral segment is created and saved. | | | | P1 | No |
| TC-PER-01-003 | Verify that user can create audience segments based on demographics | User has access to Personalize module | 1. Navigate to Personalize module. 2. Click "Create Segment". 3. Select demographic criteria (age, gender). 4. Save the segment. | Demographic audience segment is created and saved. | | 1. Go to Personalize. 2. Create Segment. 3. Select demographic conditions. 4. Configure values. 5. Save. | Demographic segment is created and saved. | | | | P1 | No |
| TC-PER-01-004 | Verify that personalized content is delivered in real-time to targeted segments | Segments and personalized experiences are configured | 1. Create a personalized experience for a segment. 2. Launch the campaign. 3. Access the page as a user belonging to the segment. 4. Verify tailored content is displayed. | Personalized content loads in real-time for users matching the targeted segment. | | 1. Create a personalized campaign targeting a specific segment. 2. Set up the content variation. 3. Launch campaign. 4. Simulate a user in the segment visiting the page. 5. Verify the personalized content displays. | User in the targeted segment sees the personalized content. User outside the segment sees the default content. | | | | P1 | No |
| TC-PER-01-005 | Verify engagement and conversion metrics for personalized experiences | Personalized campaign has been running | 1. Open the personalized campaign. 2. Navigate to Results section. 3. Review engagement metrics. 4. Review conversion metrics. | Engagement and conversion metrics are displayed for the personalized campaign. | | 1. Open personalized campaign. 2. Go to Results. 3. Review engagement rate. 4. Review conversion data. | Campaign results page shows engagement rate and conversion metrics. | | | | P1 | No |

---

### Module: Program & Workflow Management

#### TS-WRK-01: Program & Workflow Management — Planning and collaboration

| TID | TestCase Description | PreCondition | TestSteps | Expected Result | Actual Result | Steps to Execute | Expected Result | Actual Result | Status | Executed QA Name | Misc (Comments) | Priority | Is Automated |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| TC-WRK-01-001 | Verify that user can access the central planning interface | User is logged in | 1. Navigate to Plan/Program Management module. 2. View the planning dashboard. 3. Review the optimization initiatives overview. | Central planning interface loads and displays optimization initiatives. | | 1. Login to VWO. 2. Click on Plan/Program Management tab. 3. Observe the dashboard layout. | Planning dashboard is displayed with optimization initiatives or backlog items. | | | | P2 | No |
| TC-WRK-01-002 | Verify that Kanban-style workflow is available for experiment backlogs | User is in Plan module | 1. Navigate to Plan module. 2. View the experiment backlog. 3. Verify Kanban board columns. 4. Drag and drop an experiment between columns. | Kanban board is displayed with columns and experiments can be moved between states. | | 1. Go to Plan module. 2. Locate the Kanban board view. 3. Verify column headers (e.g., Backlog, In Progress, Review, Done). 4. Drag an experiment card to a different column. | Kanban board columns are visible. Experiment card moves to the new column on drop. | | | | P2 | No |
| TC-WRK-01-003 | Verify that collaboration tools for distributed teams are functional | User is in Plan module | 1. Open an experiment or initiative. 2. Use collaboration features (comments, @mentions). 3. Verify team members can view and respond. | Collaboration features work and updates are visible to team members. | | 1. Open an experiment card in the Kanban board. 2. Add a comment. 3. Mention a team member using @. 4. Ask the team member to view and respond. | Comment is saved. Team member receives notification and can view and reply. | | | | P2 | No |

---

### Module: Integration Connectors

#### TS-INT-01: Integration Connectors — Third-party platform integration

| TID | TestCase Description | PreCondition | TestSteps | Expected Result | Actual Result | Steps to Execute | Expected Result | Actual Result | Status | Executed QA Name | Misc (Comments) | Priority | Is Automated |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| TC-INT-01-001 | Verify that VWO integrates with Shopify | User has a Shopify account | 1. Navigate to Integrations section. 2. Select Shopify from the connector list. 3. Authenticate with Shopify account. 4. Configure integration settings. 5. Test data synchronization. | Shopify integration is configured successfully and data synchronizes between VWO and Shopify. | | 1. Go to Integrations → Shopify. 2. Click Connect. 3. Authenticate with Shopify credentials. 4. Select data to sync. 5. Save configuration. 6. Verify test data flow. | Integration is connected. Data flows between VWO and Shopify as configured. | | | | P1 | No |
| TC-INT-01-002 | Verify that VWO integrates with Salesforce | User has a Salesforce account | 1. Navigate to Integrations section. 2. Select Salesforce from the connector list. 3. Authenticate. 4. Configure integration. 5. Test data synchronization. | Salesforce integration is configured successfully and data synchronizes. | | 1. Go to Integrations → Salesforce. 2. Click Connect. 3. Authenticate. 4. Configure mapping. 5. Save. 6. Verify sync. | Salesforce integration is active and syncing data with VWO. | | | | P1 | No |
| TC-INT-01-003 | Verify that VWO integrates with Segment | User has a Segment account | 1. Navigate to Integrations. 2. Select Segment. 3. Configure and authenticate. 4. Test data flow. | Segment integration is configured and data flows correctly. | | 1. Go to Integrations → Segment. 2. Connect and authenticate. 3. Configure data mapping. 4. Verify events are forwarded. | Segment integration is active. Events from VWO appear in Segment. | | | | P1 | No |
| TC-INT-01-004 | Verify that VWO integrates with Snowflake | User has a Snowflake account | 1. Navigate to Integrations. 2. Select Snowflake. 3. Configure connection. 4. Test data sync. | Snowflake integration is configured and data syncs correctly. | | 1. Go to Integrations → Snowflake. 2. Enter connection details. 3. Configure sync settings. 4. Verify data in Snowflake. | Snowflake integration is active. Experiment and insight data is available in Snowflake. | | | | P1 | No |
| TC-INT-01-005 | Verify that VWO integrates with WordPress | User has a WordPress site | 1. Navigate to Integrations. 2. Select WordPress. 3. Install/enable the plugin or connector. 4. Test connection. | WordPress integration is configured and VWO tracking is functional on the WordPress site. | | 1. Go to Integrations → WordPress. 2. Follow setup instructions. 3. Verify tracking code is active on WordPress site. | WordPress integration is active. VWO tracking code loads on the WordPress site. | | | | P1 | No |
| TC-INT-01-006 | Verify that VWO integrates with Drupal | User has a Drupal site | 1. Navigate to Integrations. 2. Select Drupal. 3. Configure integration. 4. Test connection. | Drupal integration is configured and VWO tracking is functional. | | 1. Go to Integrations → Drupal. 2. Follow setup instructions. 3. Verify tracking code presence. | Drupal integration is active. VWO functionality works on the Drupal site. | | | | P1 | No |
| TC-INT-01-007 | Verify integration with CDPs and analytics systems | User has access to a CDP or analytics platform | 1. Navigate to Integrations. 2. Select the CDP/analytics system from the list. 3. Configure and authenticate. 4. Test data flow. | CDP/analytics integration is configured and data flows correctly between systems. | | 1. Go to Integrations section. 2. Select the target CDP or analytics system. 3. Authenticate and configure. 4. Verify data exchange. | Integration is connected and data is synchronized. | | | | P1 | No |
| TC-INT-01-008 | Verify that unsupported integration shows appropriate error — Negative | User attempts to connect an unsupported system | 1. Navigate to Integrations. 2. Attempt to configure an unsupported system manually. 3. Enter invalid or malformed endpoint. 4. Save. | Appropriate error message is displayed indicating unsupported integration or invalid configuration. | | 1. Go to Integrations. 2. Attempt to add a custom integration with invalid API endpoint. 3. Click Save. | Error message is displayed: "Integration configuration is invalid" or similar. | | | | P1 | No |

---

### Module: Security & Compliance

#### TS-SEC-01: Security — 2FA, RBAC, and activity logs

| TID | TestCase Description | PreCondition | TestSteps | Expected Result | Actual Result | Steps to Execute | Expected Result | Actual Result | Status | Executed QA Name | Misc (Comments) | Priority | Is Automated |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| TC-SEC-01-001 | Verify that Two-Factor Authentication (2FA) can be enabled for user accounts | User has access to account settings | 1. Navigate to Account Settings. 2. Select Security section. 3. Enable Two-Factor Authentication. 4. Configure 2FA method. 5. Verify setup. | 2FA is enabled successfully and prompts for second factor during login. | | 1. Go to Account Settings → Security. 2. Toggle 2FA on. 3. Select 2FA method (authenticator app or SMS). 4. Complete setup. 5. Log out and log back in. | 2FA prompt appears during login after entering password. Setup completes successfully. | | | | P0 | No |
| TC-SEC-01-002 | Verify that Role-Based Access Control (RBAC) restricts features based on user role | Multiple user roles exist in the system | 1. Log in as a user with limited role. 2. Attempt to access restricted features. 3. Verify access is denied. 4. Log in as an admin user. 5. Verify same features are accessible. | RBAC correctly restricts access based on assigned user roles. | | 1. Login as a "Viewer" role user. 2. Attempt to create a new experiment. 3. Observe access denied or disabled controls. 4. Login as "Admin" role user. 5. Verify create experiment is available. | Viewer cannot create experiment (button disabled or hidden). Admin can create experiment. | | | | P0 | No |
| TC-SEC-01-003 | Verify that activity logs capture user actions | User performs various actions in the platform | 1. Perform an action (create experiment, modify variation). 2. Navigate to Activity Logs. 3. Verify the action is logged with timestamp, user, and action details. | Activity logs capture user actions with relevant metadata (timestamp, user, action type, details). | | 1. Create a new A/B test with a specific name. 2. Go to Settings → Activity Logs. 3. Search or filter for the create action. 4. Verify log entry contains timestamp, username, and action description. | Activity log entry is present with all relevant metadata for the performed action. | | | | P0 | No |
| TC-SEC-01-004 | Verify that unauthorized users cannot access protected endpoints without authentication | User is not logged in | 1. Log out of the application. 2. Attempt to directly access a protected page or API endpoint. 3. Verify access is denied. | Unauthenticated users are redirected to login or receive an authentication error. | | 1. Log out of VWO. 2. Attempt to navigate directly to an experiment configuration URL. 3. Observe system behavior. | User is redirected to login page or receives 401 Unauthorized error. | | | | P0 | No |

---

#### TS-CMP-01: Data Privacy — GDPR, CCPA compliance

| TID | TestCase Description | PreCondition | TestSteps | Expected Result | Actual Result | Steps to Execute | Expected Result | Actual Result | Status | Executed QA Name | Misc (Comments) | Priority | Is Automated |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| TC-CMP-01-001 | Verify that GDPR consent mechanisms are in place for tracking and data collection | User has a website with VWO tracking | 1. Access a website with VWO tracking. 2. Observe cookie consent banner. 3. Accept cookies. 4. Verify tracking is enabled. 5. Reject cookies. 6. Verify tracking is disabled. | GDPR-compliant consent mechanism is displayed. Tracking respects user consent choices. | | 1. Visit the website where VWO is active. 2. Check for cookie consent banner. 3. Accept all cookies. 4. Verify VWO tracking loads. 5. Clear cookies. 6. Reject cookies. 7. Verify VWO tracking is disabled. | Cookie consent banner is displayed. VWO tracking activates on consent and deactivates on rejection. | | | | P0 | No |
| TC-CMP-01-002 | Verify that user data can be exported/deleted upon request (Data Subject Rights) | User data exists in the system | 1. Submit a data export request. 2. Verify exported data includes all user-related data. 3. Submit a data deletion request. 4. Verify data is removed. | Data export returns complete user data. Data deletion removes user data as per GDPR/CCPA requirements. | | 1. Trigger data export for a test user. 2. Download and review the export file. 3. Trigger data deletion for the same user. 4. Verify user data is removed from the system. | Export file contains all relevant user data. After deletion, user data is no longer present in the system. | | | | P0 | No |

---

### Module: Performance & Scalability

#### TS-PRF-01: Performance — Response time and load handling

| TID | TestCase Description | PreCondition | TestSteps | Expected Result | Actual Result | Steps to Execute | Expected Result | Actual Result | Status | Executed QA Name | Misc (Comments) | Priority | Is Automated |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| TC-PRF-01-001 | Verify that editing workflow completes within 2 seconds under normal load | Platform is under normal load conditions | 1. Measure response time for opening an experiment in the Visual Editor. 2. Measure response time for saving variation changes. 3. Record response times. | Response time for editing workflows is within 2 seconds. | | 1. Use a timing tool or browser developer tools. 2. Open an experiment in Visual Editor. 3. Record the load time. 4. Make a change and save. 5. Record the save time. 6. Repeat 10 times and calculate average. | Average response time for editing operations is less than 2000ms (2 seconds). | | | | P0 | No |
| TC-PRF-01-002 | Verify platform performance under high visitor volumes | Performance testing tools are configured | 1. Simulate high visitor traffic using load testing tools. 2. Monitor website response times. 3. Monitor VWO dashboard responsiveness. 4. Record performance metrics. | Platform maintains performance without significant degradation under high visitor volumes. | | 1. Configure load testing tool to simulate high traffic. 2. Ramp up concurrent users. 3. Monitor VWO dashboard and experiment load times. 4. Analyze response times. | Response times remain within acceptable thresholds under high visitor load. No performance loss. | | | | P0 | No |
| TC-PRF-01-003 | Verify platform scalability to handle concurrent user operations | Multiple test users are available | 1. Have multiple users simultaneously log in. 2. Concurrently create experiments. 3. Concurrently view reports. 4. Monitor system stability and response times. | Platform handles concurrent operations without errors or significant performance degradation. | | 1. Coordinate 10+ testers to perform actions simultaneously. 2. Each tester creates an experiment. 3. Each tester views dashboards. 4. Monitor for errors and performance issues. | All concurrent operations complete successfully. No timeouts or errors reported. | | | | P0 | No |

#### TS-RLB-01: Reliability — Platform uptime and stability

| TID | TestCase Description | PreCondition | TestSteps | Expected Result | Actual Result | Steps to Execute | Expected Result | Actual Result | Status | Executed QA Name | Misc (Comments) | Priority | Is Automated |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| TC-RLB-01-001 | Verify platform availability over extended period (99.9% uptime) | Monitoring tools are in place | 1. Monitor platform availability continuously. 2. Track uptime percentage over a defined period. 3. Record any downtime incidents. | Platform achieves 99.9% uptime over the measurement period. | | 1. Set up uptime monitoring for https://app.vwo.com/. 2. Monitor over a 30-day period. 3. Calculate uptime percentage. 4. Document any outages. | Uptime is 99.9% or higher. Any downtime is within the SLA allowance. | | | | P1 | No |
| TC-RLB-01-002 | Verify that experiment data is not lost during platform maintenance or restart | Experiment data exists in the system | 1. Note current experiment data state. 2. Trigger platform maintenance or restart. 3. After service restoration, verify experiment data integrity. | Experiment data remains intact after maintenance or restart. | | 1. Record experiment metrics. 2. Perform maintenance/restart. 3. Log back in. 4. Navigate to the same experiments. 5. Verify all data is preserved. | All experiment data is preserved and accessible after maintenance/restart. | | | | P1 | No |

---

### Module: Regression

#### TS-REG-01: End-to-end regression coverage

| TID | TestCase Description | PreCondition | TestSteps | Expected Result | Actual Result | Steps to Execute | Expected Result | Actual Result | Status | Executed QA Name | Misc (Comments) | Priority | Is Automated |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| TC-REG-01-001 | Regression: Full A/B test lifecycle — Create, launch, monitor, and conclude | User is logged in with full access | 1. Create a new A/B test with hypothesis. 2. Add variations using Visual Editor. 3. Configure audience targeting. 4. Set custom metrics. 5. Launch the test. 6. Monitor results on dashboard. 7. Review SmartStats analysis. 8. Conclude test with a winner. 9. Verify winner application. | Complete A/B test lifecycle executes successfully without errors. | | 1. Navigate through entire A/B testing workflow sequentially. 2. Execute each step and verify success at each stage. 3. Confirm the winning variation can be applied. | All A/B test lifecycle steps complete successfully. Winning variation is applicable. | | | | P1 | No |
| TC-REG-01-002 | Regression: Create booking flow — Insights → Heatmap → Session Recording → Funnel | User has access to Insights | 1. Navigate to Insights module. 2. Generate a click heatmap. 3. View session recordings. 4. Create a funnel. 5. Analyze drop-off points. 6. Correlate insights with test outcomes. | All Insights features function correctly and insights can be correlated with experiments. | | 1. Generate a heatmap for a key page. 2. Play a session recording. 3. Create a funnel. 4. Review data correlating insights to test outcomes. | All Insights features work end-to-end. Correlation between insights and experiment data is functional. | | | | P1 | No |
| TC-REG-01-003 | Regression: Personalization campaign — Segment → Content → Launch → Measure | User has access to Personalize | 1. Create an audience segment. 2. Configure personalized content. 3. Launch campaign. 4. Verify targeting. 5. Review engagement and conversion metrics. | Complete personalization workflow executes successfully. | | 1. Full personalization lifecycle execution. 2. Verify segment targeting. 3. Verify content delivery. 4. Verify metric tracking. | Personalization campaign launches and delivers targeted content with tracked metrics. | | | | P1 | No |
| TC-REG-01-004 | Regression: Integration data flow — Connect → Sync → Verify | Integrations are configured | 1. Verify each integration is active. 2. Trigger data sync. 3. Verify data reaches the external system. 4. Verify VWO receives data from the external system. | All integrations synchronize data bidirectionally (where applicable). | | 1. Check integration status for all connectors. 2. Perform data sync. 3. Verify data in both systems. | All integrations are active and syncing data correctly. | | | | P1 | No |
| TC-REG-01-005 | Regression: Security controls — 2FA, RBAC, Activity Logs | Security features are configured | 1. Verify 2FA prompt during login. 2. Verify RBAC restrictions. 3. Verify activity log entries for recent actions. 4. Verify data privacy controls. | All security and compliance controls function as expected. | | 1. Login with 2FA. 2. Test RBAC with different roles. 3. Review activity logs. | All security controls are operational. Activity logs capture recent actions accurately. | | | | P1 | No |

---

## Requirement Traceability Matrix (RTM)

| PRD Ref | Requirement | Test Case IDs |
|---|---|
| FR1 | A/B, Split URL & Multivariate Testing | TC-EXP-01-001 to TC-EXP-01-012, TC-EXP-02-001 to TC-EXP-02-004, TC-EXP-03-001, TC-EXP-03-002 |
| FR2 | SmartStats Engine — Bayesian analysis | TC-EXP-01-005, TC-EXP-02-003, TC-EXP-03-002, TC-EXP-04-001, TC-EXP-04-002 |
| FR3 | Visual & Code Editor — WYSIWYG and developer-level setup | TC-EXP-05-001 to TC-EXP-05-004 |
| FR4 | Heatmaps & Session Recordings | TC-INS-01-001 to TC-INS-01-004, TC-INS-02-001, TC-INS-02-002, TC-INS-03-001, TC-INS-03-002, TC-INS-04-001, TC-INS-04-002 |
| FR5 | Audience Targeting | TC-EXP-01-003, TC-EXP-02-004, TC-EXP-06-001 to TC-EXP-06-003 |
| FR6 | Real-time Reporting & Dashboards | TC-EXP-07-001, TC-EXP-07-002 |
| FR7 | Personalization Engine | TC-PER-01-001 to TC-PER-01-005 |
| FR8 | Integration Connectors | TC-INT-01-001 to TC-INT-01-008 |
| FR9 | Collaboration & Workflow Management | TC-WRK-01-001 to TC-WRK-01-003 |
| NFR – Performance | System responds within 2 seconds for editing workflows | TC-PRF-01-001, TC-PRF-01-002 |
| NFR – Security | 2FA, role-based access control, activity logs | TC-SEC-01-001 to TC-SEC-01-004 |
| NFR – Scalability | Support high visitor volumes without performance loss | TC-PRF-01-002, TC-PRF-01-003 |
| NFR – Data Privacy | Compliance with GDPR, CCPA, and regional data policies | TC-CMP-01-001, TC-CMP-01-002 |
| NFR – Reliability | 99.9% uptime SLA for enterprise customers | TC-RLB-01-001, TC-RLB-01-002 |
| All | Full Regression Coverage | TC-REG-01-001 to TC-REG-01-005 |
