<h1>Next CRM Change Log</h1>
<p>Next CRM &mdash; Integrating Frappe CRM seamlessly with ERPNext's CRM Module</p>
<p>Discuss forum link: </p> <a
        href="https://discuss.frappe.io/t/next-crm-integrating-frappe-crm-seamlessly-with-erpnexts-crm-module/138001">https://discuss.frappe.io/t/next-crm-integrating-frappe-crm-seamlessly-with-erpnexts-crm-module/138001</a>
<p>GitHub repo link: <a
        href="https://www.google.com/url?q=https://github.com/rtCamp/next-crm&amp;sa=D&amp;source=editors&amp;ust=1732616433070738&amp;usg=AOvVaw3sYL22WLc4ma0Ss_6TJ9W-">https://github.com/rtCamp/next-crm</a>
</p>
<h2>DocType replacements at a glance</h2>
<p>In Next CRM, we have replaced several DocTypes from Frappe CRM with the corresponding DocTypes from ERPNext. Below is a quick comparison of the replacements:</p>
<p>For more detailed information, including the module each replacement belongs to, newly introduced fields, and other changes, please proceed to the <a href="https://github.com/rtCamp/next-crm/wiki/#doctype-changes-in-detail">next section</a></p>
<table>
    <tr>
        <th colspan="1" rowspan="1">
            <p>Frappe CRM</p>
        </th>
        <th colspan="1" rowspan="1">
            <p>Next CRM</p>
        </th>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>Organization</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Customer</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>CRM Industry</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Industry Type</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>CRM Territory</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Territory</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>CRM Holiday</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Holiday</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>CRM Holiday List</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Holiday List</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>CRM Lead</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Lead</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>CRM Lead Source</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Lead Source</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>CRM Deal</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Opportunity</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>CRM Service Day</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Service Day</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>CRM Service Level Priority</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Service Level Priority</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>CRM Task</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>ToDo</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>FCRM Note</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>NCRM Note</p>
        </td>
    </tr>
</table>
<h2>DocTypes retained from Frappe CRM</h2>
<p>The following DocTypes have been retained from the Frappe CRM app due to the lack of direct replacements in ERPNext or because their replacement would require non-trivial customizations to existing DocTypes:</p>
<table>
    <tr>
        <th colspan="1" rowspan="1">
            <p>Name</p>
        </th>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>CRM Form Script</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>Twilio Settings</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>CRM Call Log</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>Twilio Agents</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>FCRM Note</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>CRM Communication Status</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>CRM Status Change Log</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>CRM Contacts</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>CRM Service Level Agreement</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>ERPNext CRM Settings</p>
        </td>
    </tr>
</table>
<h2>DocTypes kept from Frappe CRM for UI</h2>
<p>The following DocTypes are kept for the purpose of tweaking Next CRM UI or
    functionality.</p>
<table>
    <tr>
        <th colspan="1" rowspan="1">
            <p>Name</p>
        </th>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>CRM View Settings</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>CRM Fields Layout</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>CRM Settings</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>CRM Notification</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>CRM Lead Status</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>CRM Deal Status</p>
        </td>
    </tr>
</table>
<h2>DocType changes in detail</h2>
<p>Changes done to DocTypes in detail, such as what all new fields are introduced, what doctypes are replaced with which and what properties are changed.</p>
<h3>CRM Lead</h3>
<table>
    <tr>
        <th colspan="1" rowspan="1">
            <p>Replaced With</p>
        </th>
        <th colspan="1" rowspan="1">
            <p>Module</p>
        </th>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>Lead</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>CRM</p>
        </td>
    </tr>
</table>
<h4>Field mapping:</h4>
<table>
    <tr>
        <th colspan="2" rowspan="1">
            <p>ERPNext</p>
        </th>
        <th colspan="2" rowspan="1">
            <p>Frappe CRM</p>
        </th>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>Organization Name</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>company_name</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Organization</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>organization</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>NOT PRESENT</p>
        </td>
        <td colspan="1" rowspan="1">
            <p></p>
        </td>
        <td colspan="1" rowspan="1">
            <p>SLA Fields</p>
        </td>
        <td colspan="1" rowspan="1">
            <p></p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>NOT PRESENT</p>
        </td>
        <td colspan="1" rowspan="1">
            <p></p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Converted</p>
        </td>
        <td colspan="1" rowspan="1">
            <p></p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>NOT PRESENT</p>
        </td>
        <td colspan="1" rowspan="1">
            <p></p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Log</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>status_change_log</p>
        </td>
    </tr>
</table>
<h4>New fields introduced:</h4>
<table>
    <tr>
        <th colspan="1" rowspan="1">
            <p>Name</p>
        </th>
        <th colspan="1" rowspan="1">
            <p>Field Name</p>
        </th>
        <th colspan="1" rowspan="1">
            <p>Field Type</p>
        </th>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>Converted</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>converted</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Check</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>SLA</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>sla</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Link</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>SLA Creation</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>sla_creation</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Datetime</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>SLA Status</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>sla_status</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Select</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>Communication Status</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>communication_status</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Link</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>Response By</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>response_by</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Datetime</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>First Response Time</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>first_response_time</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Duration</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>First Responded On</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>first_responded_on</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Datetime</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>Log</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>status_change_log</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Child Table</p>
        </td>
    </tr>
</table>
<h4>Property Setter:</h4>
<table>
    <tr>
        <th colspan="1" rowspan="1">
            <p>Name</p>
        </th>
        <th colspan="1" rowspan="1">
            <p>Old Field Type</p>
        </th>
        <th colspan="1" rowspan="1">
            <p>New Field Type</p>
        </th>
        <th colspan="1" rowspan="1">
            <p>Options</p>
        </th>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>Status</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Select</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Link</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>CRM Lead Status</p>
        </td>
    </tr>
</table>
<p></p>
<h3>CRM Deal</h3>
<table>
    <tr>
        <th colspan="1" rowspan="1">
            <p>Replaced With</p>
        </th>
        <th colspan="1" rowspan="1">
            <p>Module</p>
        </th>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>Opportunity</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>CRM</p>
        </td>
    </tr>
</table>
<h4>Field mapping:</h4>
<table>
    <tr>
        <th colspan="2" rowspan="1">
            <p>ERPNext</p>
        </th>
        <th colspan="2" rowspan="1">
            <p>Frappe CRM</p>
        </th>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>Party</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>party_name</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Lead</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>lead</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>Opportunity Owner</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>opportunity_owner</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Deal Owner</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>deal_owner</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>Opportunity Date</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>transaction_date</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Close Date</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>close_date</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>NOT PRESENT</p>
        </td>
        <td colspan="1" rowspan="1">
            <p></p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Next Step</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>next_step</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>Probability (%)</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>probability</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Probability</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>probability</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>DIFFERENT TYPE</p>
        </td>
        <td colspan="1" rowspan="1">
            <p></p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Status</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>status</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>Company</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>company</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Organization</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>organization</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>Series</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>naming_series</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Naming Series</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>naming_series</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>Contacts</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Fields</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Contacts</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>CHILD TABLE</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>NOT PRESENT</p>
        </td>
        <td colspan="1" rowspan="1">
            <p></p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Lead Name</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>lead_name</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>Customer Name</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>customer_name</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Organization Name</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>organization_name</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>Opportunity Amount</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>opportunity_amount</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Amount</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>annual_revenue</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>NOT PRESENT</p>
        </td>
        <td colspan="1" rowspan="1">
            <p></p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Salutation</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>salutation</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>NOT PRESENT</p>
        </td>
        <td colspan="1" rowspan="1">
            <p></p>
        </td>
        <td colspan="1" rowspan="1">
            <p>First Name</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>first_name</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>NOT PRESENT</p>
        </td>
        <td colspan="1" rowspan="1">
            <p></p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Last Name</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>last_name</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>Contact Email</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>contact_email</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Email</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>email</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>Contact Mobile</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>contact_mobile</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Mobile No</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>mobile_no</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>Phone</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>phone</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Phone</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>phone</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>NOT PRESENT</p>
        </td>
        <td colspan="1" rowspan="1">
            <p></p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Gender</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>gender</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>Contact Person</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>contact_person</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Contact</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>contact</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>NOT PRESENT</p>
        </td>
        <td colspan="1" rowspan="1">
            <p></p>
        </td>
        <td colspan="1" rowspan="1">
            <p>SLA Fields</p>
        </td>
        <td colspan="1" rowspan="1">
            <p></p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>NOT PRESENT</p>
        </td>
        <td colspan="1" rowspan="1">
            <p></p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Log</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>status_change_log</p>
        </td>
    </tr>
</table>
<h4>Field not added:</h4>
<table>
    <tr>
        <th colspan="1" rowspan="1">
            <p>Name</p>
        </th>
        <th colspan="1" rowspan="1">
            <p>Field Name</p>
        </th>
        <th colspan="1" rowspan="1">
            <p>Field Type</p>
        </th>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>Next Step</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>next_step</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Data</p>
        </td>
    </tr>
</table>
<h4>New fields introduced:</h4>
<table>
    <tr>
        <th colspan="1" rowspan="1">
            <p>Name</p>
        </th>
        <th colspan="1" rowspan="1">
            <p>Field Name</p>
        </th>
        <th colspan="1" rowspan="1">
            <p>Field Type</p>
        </th>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>Customer</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>customer</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Link</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>SLA</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>sla</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Link</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>SLA Creation</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>sla_creation</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Datetime</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>SLA Status</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>sla_status</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Select</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>Communication Status</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>communication_status</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Link</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>Response By</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>response_by</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Datetime</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>First Response Time</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>first_response_time</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Duration</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>First Responded On</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>first_responded_on</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Datetime</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>Lead</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>lead</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Link</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>Contacts</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>contacts</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Child Table</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>Salutation</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>salutation</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Link</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>First Name</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>first_name</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Data</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>Last Name</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>last_name</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Data</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>Gender</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>gender</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Link</p>
        </td>
    </tr>
</table>
<h4>Property Setter:</h4>
<table>
    <tr>
        <th colspan="1" rowspan="1">
            <p>Name</p>
        </th>
        <th colspan="1" rowspan="1">
            <p>Old Field Type</p>
        </th>
        <th colspan="1" rowspan="1">
            <p>New Field Type</p>
        </th>
        <th colspan="1" rowspan="1">
            <p>Options</p>
        </th>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>Status</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Select</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Link</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>CRM Deal Status</p>
        </td>
    </tr>
</table>

<table>
    <tr>
        <th colspan="1" rowspan="1">
            <p>Name</p>
        </th>
        <th colspan="1" rowspan="1">
            <p>Field Type</p>
        </th>
        <th colspan="1" rowspan="1">
            <p>Default</p>
        </th>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>Opportunity From</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>opportunity_from</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Lead</p>
        </td>
    </tr>
</table>
<p></p>
<h3>CRM Territory</h3>
<table>
    <tr>
        <th colspan="1" rowspan="1">
            <p>Replaced With</p>
        </th>
        <th colspan="1" rowspan="1">
            <p>Module</p>
        </th>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>Territory</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Setup</p>
        </td>
    </tr>
</table>
<h4>Field mapping:</h4>
<table>
    <tr>
        <th colspan="2" rowspan="1">
            <p>ERPNext</p>
        </th>
        <th colspan="2" rowspan="1">
            <p>Frappe CRM</p>
        </th>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>Parent Territory</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>parent_territory</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Parent CRM Territory</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>parent_crm_territory</p>
        </td>
    </tr>
</table>
<p></p>
<h3>CRM Service Day</h3>
<table>
    <tr>
        <th colspan="1" rowspan="1">
            <p>Replaced With</p>
        </th>
        <th colspan="1" rowspan="1">
            <p>Module</p>
        </th>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>Service Day</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Support</p>
        </td>
    </tr>
</table>
<p></p>
<h3>CRM Holiday</h3>
<table>
    <tr>
        <th colspan="1" rowspan="1">
            <p>Replaced With</p>
        </th>
        <th colspan="1" rowspan="1">
            <p>Module</p>
        </th>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>Holiday</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Setup</p>
        </td>
    </tr>
</table>
<h4>Field mapping:</h4>
<table>
    <tr>
        <th colspan="2" rowspan="1">
            <p>ERPNext</p>
        </th>
        <th colspan="2" rowspan="1">
            <p>Frappe CRM</p>
        </th>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>Date</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>holiday_date</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Date</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>date</p>
        </td>
    </tr>
</table>
<p></p>
<h3>CRM Holiday List</h3>
<table>
    <tr>
        <th colspan="1" rowspan="1">
            <p>Replaced With</p>
        </th>
        <th colspan="1" rowspan="1">
            <p>Module</p>
        </th>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>Holiday List</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Setup</p>
        </td>
    </tr>
</table>
<p></p>
<h3>CRM Lead Source</h3>
<table>
    <tr>
        <th colspan="1" rowspan="1">
            <p>Replaced With</p>
        </th>
        <th colspan="1" rowspan="1">
            <p>Module</p>
        </th>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>Lead Source</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>CRM</p>
        </td>
    </tr>
</table>
<p></p>
<h3>CRM Industry</h3>
<table>
    <tr>
        <th colspan="1" rowspan="1">
            <p>Replaced With</p>
        </th>
        <th colspan="1" rowspan="1">
            <p>Module</p>
        </th>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>Industry Type</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Selling</p>
        </td>
    </tr>
</table>
<p></p>
<h3>CRM Organization</h3>
<table>
    <tr>
        <th colspan="1" rowspan="1">
            <p>Replaced With</p>
        </th>
        <th colspan="1" rowspan="1">
            <p>Module</p>
        </th>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>Customer</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Selling</p>
        </td>
    </tr>
</table>
<h4>New fields introduced:</h4>
<table>
    <tr>
        <th colspan="1" rowspan="1">
            <p>Name</p>
        </th>
        <th colspan="1" rowspan="1">
            <p>Field Name</p>
        </th>
        <th colspan="1" rowspan="1">
            <p>Field Type</p>
        </th>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>Annual Revenue</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>annual_revenue</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Currency</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>No. of Employees</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>no_of_employees</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Select</p>
        </td>
    </tr>
</table>
<h4>Field mapping:</h4>
<table>
    <tr>
        <th colspan="2" rowspan="1">
            <p>ERPNext</p>
        </th>
        <th colspan="2" rowspan="1">
            <p>Frappe CRM</p>
        </th>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>Company</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>company_name</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Organization Name</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>organization_name</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>Default Currency</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>default_currency</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Currency</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>currency</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>Image</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>image</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Organization Logo</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>organization_logo</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>NOT PRESENT</p>
        </td>
        <td colspan="1" rowspan="1">
            <p></p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Annual Revenue</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>annual_revenue</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>Customer Primary Address</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>customer_primary_address</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Address</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>address</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>NOT PRESENT</p>
        </td>
        <td colspan="1" rowspan="1">
            <p></p>
        </td>
        <td colspan="1" rowspan="1">
            <p>No. of Employees</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>no_of_employees</p>
        </td>
    </tr>
</table>
<p></p>
<h3>CRM Service Level Priority</h3>
<table>
    <tr>
        <th colspan="1" rowspan="1">
            <p>Replaced With</p>
        </th>
        <td colspan="1" rowspan="1">
            <p>Service Level Priority</p>
        </td>
    </tr>
    <tr>
        <th colspan="1" rowspan="1">
            <p>Module</p>
        </th>
        <td colspan="1" rowspan="1">
            <p>Support</p>
        </td>
    </tr>
</table>
<p></p>
<h3>CRM Task</h3>
<table>
    <tr>
        <th colspan="1" rowspan="1">
            <p>Replaced With</p>
        </th>
        <th colspan="1" rowspan="1">
            <p>Module</p>
        </th>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>ToDo</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Desk</p>
        </td>
    </tr>
</table>
<h4>Field mapping:</h4>
<table>
    <tr>
        <th colspan="2" rowspan="1">
            <p>ERPNext</p>
        </th>
        <th colspan="2" rowspan="1">
            <p>Frappe CRM</p>
        </th>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>Reference Type</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>reference_type</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Reference Docname</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>reference_doctype</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>Reference Name</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>reference_name</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Reference DocType</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>reference_docname</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>Allocated To</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>allocated_to</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Assigned To</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>assigned_to</p>
        </td>
    </tr>
</table>
<h4>Property Setter:</h4>
<table>
    <tr>
        <th colspan="1" rowspan="1">
            <p>Name</p>
        </th>
        <th colspan="1" rowspan="1">
            <p>Field Type</p>
        </th>
        <th colspan="1" rowspan="1">
            <p>Default</p>
        </th>
        <td colspan="1" rowspan="1">
            <p>Old Options</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>New Options</p>
        </td>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>Status</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Select</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Open</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Open</p>
            <p>Closed</p>
            <p>Cancelled</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Backlog</p>
            <p>Open</p>
            <p>In Progress</p>
            <p>Closed</p>
            <p>Cancelled</p>
        </td>
    </tr>
</table>
<h4>New fields introduced:</h4>
<table>
    <tr>
        <th colspan="1" rowspan="1">
            <p>Name</p>
        </th>
        <th colspan="1" rowspan="1">
            <p>Field Name</p>
        </th>
        <th colspan="1" rowspan="1">
            <p>Field Type</p>
        </th>
    </tr>
    <tr>
        <td colspan="1" rowspan="1">
            <p>Title</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>custom_title</p>
        </td>
        <td colspan="1" rowspan="1">
            <p>Data</p>
        </td>
    </tr>
</table>