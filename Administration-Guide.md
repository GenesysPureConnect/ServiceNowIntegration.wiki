##Configure Service-Now

###Oauth Module
The first step is to activate the oauth module inside Service-Now. On newer instances, this is turned on by default. Here is the full guide; however, I will go through the quick steps. [Oauth Guide](http://wiki.servicenow.com/index.php?title=OAuth_Setup#gsc.tab=0)

1. Enter sys_properties.list in the navigation filter.
2. Search for the com.snc.platform.security.oauth
3. If it does not exist, click new
4. Set the property to true and save

With the Oauth module active, we need to create an oauth application.
In the navigation filter, search oauth. Select the 'System OAuth' -> Application Registry
Click New and name the Application. Write down the clientID and clientSecret, we will need them later

###Service Account
In Service-Now create a new user as a service account.
Give this new user the necessary roles to create records for your use. Also give them the 'rest' role.
In my test instance, I gave them 'catalog', 'itil', and 'ticket_user'

##Installing Windows Service
Choose a machine with internet access and access to the CIC server. Run the installer and follow the steps.
The installation is straight forward.
Navigate to C:\Program Files (x86)\ServiceNowConnector and copy the ServiceNowConnector.exe.config file.

Update the config file with Service Account Login, Organization Name, and Oauth Client Information.
Further down the file, update the baseAddress to the fqdn for the service. 

Configure any firewalls to allow connections to the port specified in the baseAddress

##Configure Interactive Administrator

In Administrator, navigate to System Configuration -> Actions. Right Click in the right pane and add a new Action.
The default URL should be:
https://inincorpdev.service-now.com/nav_to.do?uri={URIValue}

The URI value is in the format of [recordName].do?[propery]=[value]

incident.do?sys_id=-1 will create a new incident

sys_user.do?sys_id=[id] will pop that user's information

sc_request.do?sys_id=[id] will pop the request

I would have the default value as sc_request.do?sys_id=-1 or incident.do?sys_id=-1


And that's it. Have your developer utilize the developer guide to add calls into Attendant. 