##Attendant Remote Data Query

###User Lookup
The service is currently created in a way to log in the calling user. By using Service-Now's active directory sync, your companies phone numbers can be imported and synced with service-now. This allows collecting the sys_id of the calling in user. The UserExist call will collect this information. 
Start by adding a Set Attribute Operation. We will utilize a custom attribute to collect the ani (calling in number).

Attribute: SearchANI
Value: $(Eic_RemoteTN)

Next add a new operation 'Remote Data Query'

URL: 'https://[serverName]:[port]/ServiceNowConnector/

SOAP Action: http://tempuri.org/IServiceNowConnector/UserExist

Soap Input XML:


     <?xml version="1.0" encoding="utf-8"?>
     <soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:tem="http://tempuri.org/">
        <soapenv:Header/>
        <soapenv:Body>
           <tem:UserExist>
              <tem:phone>$(SearchANI)</tem:phone>
           </tem:UserExist>
        </soapenv:Body>
     </soapenv:Envelope>

In the Data Query Output section, you can add any field within the User.cs UserResult class.
I suggest adding sys_id for future service-now operations and name.

###New Ticket
URL: 'https://[serverName]:[port]/ServiceNowConnector/

SOAP Action: http://tempuri.org/IServiceNowConnector/SubmitTicket

     <?xml version="1.0" encoding="utf-8"?>
     <soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:tem="http://tempuri.org/">
        <soapenv:Header/>
        <soapenv:Body>
           <tem:SubmitTicket>
              <tem:userId>$(userID)</tem:userId>
              <tem:description>$(Description)</tem:description>
           </tem:SubmitTicket>
       </soapenv:Body>
     </soapenv:Envelope>

Suggested output: sys_id, number, state

###Existing Ticket
URL: 'https://[serverName]:[port]/ServiceNowConnector/

SOAP Action: http://tempuri.org/IServiceNowConnector/LookupTicket

     <?xml version="1.0" encoding="utf-8"?>
     <soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:tem="http://tempuri.org/">
        <soapenv:Header/>
        <soapenv:Body>
           <tem:LookupTicket>
              <tem:num>$(TicketNumber)</tem:num>
           </tem:LookupTicket>
        </soapenv:Body>
     </soapenv:Envelope>

Suggested Output: short_description, priority, state, sys_id, number

#Extend or Customize the Service Further
##Add default Fields in Service

If you want to add a field to the specific record creation change the below line.

`string body = "{'short_description':'" + description + "','u_caller':'" + userId + "'}";`

Adding urgency here will add it to every record created through the IVR.

`string body = "{'urgency':'3','short_description':'" + description + "','u_caller':'" + userId + "'}";`

##Add parameters to pass more values from Attendant

To add additional fields to be collected from caller input, add parameters to the method and the interface of that method. This can allow collecting additional information such as: urgency or category.

`public newTicket SubmitTicket(string userId, string description)`

`public newIncident SubmitIncident(string userID, string description, int urgency)`

##Add new Service-Now Record Types

To add new record types, I suggest using an xsd to C# tool. [Xsd2Code](http://www.httputility.net/xsd-to-csharp-vb-class.aspx)

Using Service-Now's Rest API Explorer, you can test calls, get example output, and collect the proper url for your call. 