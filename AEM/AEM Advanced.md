
###### Servlets
An AEM Servlet is a Java class in Adobe Experience Manager that handles HTTP requests and generates dynamic responses, acting as a server-side script to process data, interact with backend systems, registered as an OSGi service for modularity and dynamic management. They extend Sling servlets (like SlingSafeMethodsServlet or SlingAllMethodsServlet) and use OSGi properties (like sling.servlet.paths) to map to specific URLs, allowing for custom endpoints beyond standard page rendering.

![[26.png]]

![[27.png]]

GET -> Sling Safe
POST -> Sling ALL 

![[28.png]]

![[29.png]]

Example of resource resolver in servlet:

![[30.png]]

Example of resource resolver in model:

![[31.png]]
![[32.png]]
![[33.png]]


Resource Resolver using Resource Resolver Factory:

```
create a system user
give all permissions in useradmin
In configMgr, go to apache sling service user mapping
practice.core:resolver_factory_service=tutorial-system-user

service is now associated with the user with correct level of permissions
mapping is mandatory to avoid unrestricted access
```
![[34.png]]

![[35.png]]


###### Sling servlet by resourceType

![[36.png]]

Try accessing:
```
http://localhost:4502/content/practice/us/en/simple-page/jcr:content.txt
http://localhost:4502/content/practice/us/en/simple-page/jcr:content.aem-tutorial.txt (if selector is mentioned in servlet)
```
It will work same in inherited resourceTypes
practice/components/page => practice/components/pagev3


###### Sling servlet by Path

![[37.png]]
```
http://localhost:4502/bin/aemtutorial => will return HTTP response
```
![[38.png]]
```
Certain paths are allowed by aem but path starting from /aem is not allowed, we need to configure the path in sling
Go to configMgr => Apache Sling Servlet resolver => add /aem in execution paths
```

Sling servlet POST:

![[39.png]]


###### Debugging in AEM

```
private static final Logger log = LoggerFactory.getLogger(SimpleServlet.class);

logger.info();

logs will be printed in error.log
```

AEM in debugging mode:
```bat
replace one line 25 in start.bat

if not defined CQ_JVM_OPTS set CQ_JVM_OPTS=-Xms4G -Xmx4G -Djava.awt.headless=true -agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=30303

After this, go to eclipse, open SimpleServlet.java
Right Click -> Debug As -> Debug Config -> Remote Java Application -> New Launch Config -> Change Port -> 30303 (pointed to our debugger set in start.bat)

Add breakpoints in SimpleServlet.java -> hit http://localhost:4502/content/practice/us/en/simple-page/jcr:content.aem-tutorial.txt

eclipse will open -> hit f6 (it will go through each and every line) -> hover over the objects, it will show what its holding in it or
select an object, right click and click on inspect

to manually end the debug, click on disconnect on top
```

![[40.png]]

###### Servlets Advanced

![[41.png]]
![[42.png]]

Node Modification:
```java
@Component(service = { Servlet.class })
@SlingServletResourceTypes(resourceTypes = "practice/components/page", selectors = "aem-tutorial-api", methods = HttpConstants.METHOD_POST, extensions = "txt")
@ServiceDescription("Simple Demo Servlet")
public class NodeModificationServlet extends SlingAllMethodsServlet {

	private static final long serialVersionUID = 1L;

	@Override
	protected void doPost(final SlingHttpServletRequest req, final SlingHttpServletResponse resp)
			throws ServletException, IOException {
		final Resource resource = req.getResource();
		ResourceResolver resolver = req.getResourceResolver();
		Session session = resolver.adaptTo(Session.class);
		try {
			Node node = session.getNode(resource.getPath());
			if(node.hasProperty("jcr:title")) {
			node.setProperty("jcr:title", "Title set from Node Modification Servlet");
			session.save();
		}
		} catch (PathNotFoundException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		} catch (RepositoryException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}
		resp.setContentType("text/plain");
		resp.getWriter().write("Title from Post Servlet = " + resource.getValueMap().get(JcrConstants.JCR_TITLE));
	}
}
```

WCM API:

![[43.png]]
```java
PageManager pageManager = resourceResolver.adaptTo(PageManager.class);
Page page = pageManager.getPage("/content/practice/us/en/hello-world");
```

Servlet Component:

```html
<div class="my-button-component" data-current-resource="${resource.path}">
 <h1 class="header">${properties.header}</h1>
 <h3 class="title">${properties.title}</h3>
 <button id="myButton" type="button" onclick="myButtonFunction()">${properties.approvebuttonlabel}</button>

</div>

<sly data-sly-use.clientlib="/libs/granite/sightly/templates/clientlib.html"
> 
<sly data-sly-call="${clientlib.all @ categories='aem.tutorials'}"
/>
```
```js
function myButtonFunction() {

  const servletResource = $(".my-button-component").data("current-resource");

  var settings = {
        url: servletResource + ".buttoncomponent.html",
        method: "POST",
      };

      $.ajax(settings)
        .done(function (response) {
          console.log("Success")
        })
        .fail((response) => {
          console.log("Failure")
        });
}
```

```java
@Component(service = { Servlet.class })
@SlingServletResourceTypes(resourceTypes = "practice/components/servletcomponent", selectors = "buttoncomponent", methods = HttpConstants.METHOD_GET)
@ServiceDescription("Simple Demo Servlet")
public class SimpleComponentServlet extends SlingAllMethodsServlet {

	private static final long serialVersionUID = 1L;

	@Override
	protected void doGet(final SlingHttpServletRequest req, final SlingHttpServletResponse resp)
			throws ServletException, IOException {
		final Resource resource = req.getResource();
		String statusFlag = req.getParameter("statusFlag");
		ResourceResolver resolver = req.getResourceResolver();
		Session session = resolver.adaptTo(Session.class);
		try {
			Node node = session.getNode(resource.getPath());
			resp.setContentType("text/plain");
			resp.getWriter().write("Status Flag = " + statusFlag);
		} catch (PathNotFoundException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		} catch (RepositoryException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}
	}
}
```

###### QueryBuilder

Query Builder is a server-side framework and API used to create and execute search queries against the JCR 

![[44.png]]

Basic Query:
```python
type=cq:Page
path=/content/practice/us/en
p.limit=-1
property=jcr:content/cq:template
property.value=/conf/practice/settings/wcm/templates/page-tuts
```

QueryBuilder API:
```java
QueryBuilder queryBuilder = resolver.adaptTo(QueryBuilder.class);
Query query = queryBuilder.createQuery(PredicateGroup.create(map), session);
SearchResult searchResult = query.getResult();
List<Hit> hits = searchResult.getHits();
```

QueryBuilder Servlet:
```java
@Component(service = { Servlet.class })
@SlingServletResourceTypes(resourceTypes = "practice/components/page", selectors = "query-builder", methods = HttpConstants.METHOD_POST)
@ServiceDescription("Simple Demo Servlet")
public class QueryBuilderServlet extends SlingAllMethodsServlet {

	private static final long serialVersionUID = 1L;

	@Override
	protected void doPost(final SlingHttpServletRequest req, final SlingHttpServletResponse resp)
			throws ServletException, IOException {
		final Resource resource = req.getResource();
		ResourceResolver resolver = req.getResourceResolver();
		Session session = resolver.adaptTo(Session.class);
		try {
			JsonArray resultArray = new JsonArray();
			Map<String, String> map = new HashMap<>();
			map.put("type", "cq:Page");
			map.put("path", "/content/practice/us/en");
			map.put("p.limit", "-1");
			map.put("property", "jcr:content/cq:template");
			map.put("property.value", "/conf/practice/settings/wcm/templates/tutorial-template");
			QueryBuilder queryBuilder = resolver.adaptTo(QueryBuilder.class);
			Query query = queryBuilder.createQuery(PredicateGroup.create(map), session);
			SearchResult searchResult = query.getResult();
			List<Hit> hits = searchResult.getHits();
			for (Hit hit : hits) {
				JsonObject pageObj = new JsonObject();
				pageObj.addProperty("path", hit.getPath());
				resultArray.add(pageObj);
			}
			resp.setContentType("application/json");
			resp.getWriter().write(resultArray.toString());
		} catch (IOException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		} catch (RepositoryException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		} finally {
			if (session != null) {
				session.logout();
			}
		}
	}
}
```

Exercise to retrieve which page contains our component:
```java
JsonArray resultArray = new JsonArray();
Map<String, String> map = new HashMap<>();
map.put("type", "nt:unstructured");
map.put("path", "/content/practice/us/en");
map.put("p.limit", "-1");
map.put("property", "sling:resourceType");
map.put("property.value", "practice/components/servletcomponent");
QueryBuilder queryBuilder = resolver.adaptTo(QueryBuilder.class);
Query query = queryBuilder.createQuery(PredicateGroup.create(map), session);
SearchResult searchResult = query.getResult();
List<Hit> hits = searchResult.getHits();
	for (Hit hit : hits) {
		String hitPath = hit.getPath();
		String pagePath = hitPath.split("/jcr:content")[0];
		JsonObject pageObj = new JsonObject();
		pageObj.addProperty("path", pagePath);
		resultArray.add(pageObj);

	}
resp.setContentType("application/json");
resp.getWriter().write(resultArray.toString());
```

##### Indexing in AEM
Indexing is used to increase the performance of the query and reduce the overhead on AEM i.e it improves the speed of data retrieval operations.

###### Types of Indexing - 

**Synchronous Indexing**
![[45.png]]

**Asynchronous Indexing**
![[46.png]]


![[47.png]]

Custom Index:

Create an index in /oak:index/slingResourceTypeIndex
![[48.png]]

after this, then refresh and check if indexRules is created. if not then restart instance agn
rename nt:base => nt:structured
rename prop0 => sling:resourceType
  isRegExp: true
  propertyIndex:true
  ordered:false
On slingResourceTypeIndex, reindex:true

QueryPerformance link - http://localhost:4502/libs/granite/operations/content/diagnosistools/queryPerformance.html

Go to queryperformance -> explain query -> enter query in querybuilder dropdown
It will use our custom index which is created in this step

* When deleting an index, make sure its deleted from crx and then in crx-quickstart -> repository -> index -> slingResourceTypeIndex

##### Content Fragment
A Content Fragment is a structured, reusable content entity in AEM that stores pure content without any presentation or layout. It is defined using a Content Fragment Model and can be delivered across multiple channels, including web and mobile applications, typically via APIs such as GraphQL.

A Content Fragment Model (CFM) defines the structure and allowed fields of a Content Fragment in AEM.
eg. For example, a Product Content Fragment Model may define fields like name, description, price, and image, which authors then fill while creating content fragments.

CFM is stored in /conf/practice/settings/dam/cfm/models

###### Exporting Content Fragment as json
* Can be accessed using content url of the page component then adding model.json at the end
* If directly accessing CF through dam then 
	replace /content/dam/practice/content-fragment/dani-carvajal => /api/assets/practice/content-fragment/dani-carvajal.json

For n football players - we are making a servlet
![[50.png]]

```java
@Component(service = { Servlet.class })
@SlingServletResourceTypes(resourceTypes = "practice/components/page", selectors = "football-players", methods = HttpConstants.METHOD_POST,extensions="json")
@ServiceDescription("Simple Demo Servlet")
public class FootballPlayersServlet extends SlingAllMethodsServlet {

	private static final long serialVersionUID = 1L;
	private static final Gson GSON = new Gson();

	@Override
	protected void doPost(final SlingHttpServletRequest req, final SlingHttpServletResponse resp)
			throws ServletException, IOException {
		//final Resource resource = req.getResource();
		ResourceResolver resolver = req.getResourceResolver();
		Session session = resolver.adaptTo(Session.class);
		try {
			JsonArray resultArray = new JsonArray();
			Map<String, String> map = new HashMap<>();
			map.put("type", "dam:Asset");
			map.put("path", "/content/dam/practice/content-fragments");
			map.put("p.limit", "-1");
			map.put("property", "jcr:content/data/cq:model");
			map.put("property.value", "/conf/practice/settings/dam/cfm/models/player-database");
			QueryBuilder queryBuilder = resolver.adaptTo(QueryBuilder.class);
			Query query = queryBuilder.createQuery(PredicateGroup.create(map), session);
			SearchResult searchResult = query.getResult();
			List<Hit> hits = searchResult.getHits();
			for (Hit hit : hits) {
				Resource resource = hit.getResource();
				Resource playerData = resource.getChild("jcr:content/data/master");
				JsonObject playerDataJson = new JsonObject();
				playerDataJson.addProperty("title", resource.getName());
				if(playerData != null ) {
					JsonObject dataJson = new JsonObject();
                 playerData.getValueMap().forEach((key,value) -> {
                	 if (!(key.contains("@LastModified") || key.contains("@ContentType"))){
                	 JsonElement jsonElement = GSON.toJsonTree(value);
                	 dataJson.add(key, jsonElement);
                 }
                 });
                 playerDataJson.add("data", dataJson);
			}
				resultArray.add(playerDataJson);
			}
			resp.setContentType("application/json");
			resp.getWriter().write(resultArray.toString());
		} catch (IOException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		} catch (RepositoryException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		} finally {
			if (session != null) {
				session.logout();
			}
		}
	}
}
```


##### Experience Fragment

An Experience Fragment is a reusable piece of content with layout in AEM, designed for consistent experiences across multiple pages and channels.  

Unlike Content Fragments, Experience Fragments include presentation and are meant for visual reuse.

![[54.png]]

##### Workflow

AEM workflows automate content processes by defining models, steps, participants, and executions on a payload.

* Workflow Model
  Defines the structure and sequence of steps that a workflow follows in AEM.

* Workflow Steps
  Individual actions or processes executed in a workflow, such as approval, review, or system processing.

* Participants
  users or groups assigned to perform specific steps in a workflow, typically human approval or review tasks.

* Payload
  Content or resource on which the workflow operates, such as a page, asset, or content path.

* Workflow Instance
  Running execution of a workflow model for a specific payload.

* Workflow Console
  AEM interface used to monitor, manage, and troubleshoot workflow instances.


###### Types of workflow launchers

* Event based triggering 
  Eg. Node creation, modification, deletion

* Node types and path
  Eg. Monitor specific node types and paths

If a page is created in /content/practice then execute a workflow

###### Event types:

1. Node created
2. Node modified
3. Node removed
4. Property changed

###### Trigger a workflow programmatically
```java
WorkflowSession workflowSession = resourceResolver.adaptTo(WorkflowSession.class);
WorkflowModel workflowModel = workflowSession.getModel("/runtime/model/path");
WorkflowData workflowData = workflowSession.newWorkflowData("JCR_PATH",payload);
workflowSession.startWorkflow(workflowModel,workflowData);
```

![[51.png]]

###### Custom Workflow

```java
package com.adobe.aem.tutorial.core.workflow;

import org.osgi.service.component.annotations.Component;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import com.adobe.granite.workflow.WorkflowException;
import com.adobe.granite.workflow.WorkflowSession;
import com.adobe.granite.workflow.exec.WorkItem;
import com.adobe.granite.workflow.exec.WorkflowData;
import com.adobe.granite.workflow.exec.WorkflowProcess;
import com.adobe.granite.workflow.metadata.MetaDataMap;

@Component(
    service = WorkflowProcess.class,
    property = {
        "process.label=Review Process Email Notification"
    }
)

public class ReviewProcessWorkflow implements WorkflowProcess {

    private static final Logger LOG = LoggerFactory.getLogger(ReviewProcessWorkflow.class);
    @Override
    public void execute(WorkItem workItem, WorkflowSession workflowSession, MetaDataMap metaDataMap) throws WorkflowException {
        LOG.info("Executing custom workflow process step");

        // Get the workflow data (payload)

        WorkflowData workflowData = workItem.getWorkflowData();
        String payloadPath = workflowData.getPayload().toString();
        LOG.info("Payload path: {}", payloadPath);

    }

}
```

email template created in /content/dam/practice/email-templates/pagepublishtemplate.txt
```html
<!DOCTYPE html>
<html>
<body>
    <div>
        <p>Page reviewed and published successfully. Please click on the button below to view the page.</p>
        <a href="${pageLink}">View Page</a>
    </div>
</body>
</html>
```

ReviewWorkflowProcess.java
```java
package com.adobe.aem.tutorial.core.workflow;

import java.util.HashMap;
import java.util.Map;

import javax.jcr.Node;

import org.apache.commons.lang.text.StrLookup;
import org.apache.commons.mail.HtmlEmail;
import org.apache.sling.api.resource.Resource;
import org.apache.sling.api.resource.ResourceResolver;
import org.osgi.service.component.annotations.Component;
import org.osgi.service.component.annotations.Reference;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import com.adobe.granite.workflow.WorkflowException;
import com.adobe.granite.workflow.WorkflowSession;
import com.adobe.granite.workflow.exec.WorkItem;
import com.adobe.granite.workflow.exec.WorkflowData;
import com.adobe.granite.workflow.exec.WorkflowProcess;
import com.adobe.granite.workflow.metadata.MetaDataMap;
import com.day.cq.commons.mail.MailTemplate;
import com.day.cq.mailer.MessageGateway;
import com.day.cq.mailer.MessageGatewayService;

@Component(
    service = WorkflowProcess.class, 
    property = {
        "process.label=Review Process Email Notification"
    }
)
public class ReviewProcessWorkflow implements WorkflowProcess {

    private static final Logger LOG = LoggerFactory.getLogger(ReviewProcessWorkflow.class);
    
    private static final String PUBLISH_EMAIL_TEMPLATE = "/content/dam/practice/email-templates/pagepublishedemailtemplate.txt";
    private static final String EMAIL_SUBJECT = "Page Reviewed and Published"; 
    private static final String EMAIL_RECIPIENT = "nimith.shetty@gmail.com"; 
    private static final String DOMAIN = "http://localhost:4502";
    
    @Reference
    MessageGatewayService messageGatewayService;
    
    @Override
    public void execute(WorkItem workItem, WorkflowSession workflowSession, MetaDataMap metaDataMap) throws WorkflowException {
        LOG.info("Executing custom workflow process step");

        // Get the workflow data (payload)
        WorkflowData workflowData = workItem.getWorkflowData();
        String payloadPath = workflowData.getPayload().toString();
        ResourceResolver resourceResolver = workflowSession.adaptTo(ResourceResolver.class);

        LOG.info("Payload path: {}", payloadPath);
        
        try {
        	if( payloadPath != null) {
        		String pageLink = DOMAIN + payloadPath + ".html";
        		Map<String,String> parameters = new HashMap<>();
        		parameters.put("pageLink", pageLink);
        		Resource templateResource = resourceResolver.getResource(PUBLISH_EMAIL_TEMPLATE + "/jcr:content");
        		if(templateResource != null) {
        			Node templateNode = templateResource.adaptTo(Node.class);
        			if(templateNode != null) {
        				MailTemplate mailTemplate = MailTemplate.create(PUBLISH_EMAIL_TEMPLATE, templateNode.getSession());
        				HtmlEmail email = mailTemplate.getEmail(StrLookup.mapLookup(parameters), HtmlEmail.class);
        				email.setSubject(EMAIL_SUBJECT);
        				email.addTo(EMAIL_RECIPIENT.split(","));
        				MessageGateway<HtmlEmail> messageGateway = messageGatewayService.getGateway(HtmlEmail.class);
        				if(messageGateway != null) {
        					messageGateway.send(email);
        				}else {
        					LOG.error("Error in sending email");
        				}
        			}
        		}
        	}
        }
        catch(Exception e) {
        	e.printStackTrace();
        }
    }
}
```


##### Dispatcher

![[52.png]]

###### Dispatcher Flow
![[53.png]]

###### Redirects and Rewrites
Type of Redirects:
* 301 Permanent Redirect
* 302 Temporary Redirect

L = last, PT = Pass through(rewrite), R = Redirect

*  RewriteRule ^/simple-servlet$ /content/practice/us/en/hello-world.html [R=301,L]
If the user hits /simple-servlet => it will redirect to  /content/practice/us/en/hello-world.html

* RewriteRule ^/simple-servlet$ /content/practice/us/en/hello-world.html [PT,L]
If the user hits /simple-servlet => url will stay  /simple-servlet but the page shown will be  /content/practice/us/en/hello-world.html

* RewriteRule ^/(simpleservlet|simple-servlet)$ /content/practice/us/en/simple-servlet.html [PT,L]
OR condition

* RewriteRule ^/(.+)\.html /$1 [R=301,L]
If the user hits /anythinghere.html => redirects to /anythinghere

* RewriteCond %{REQUEST_URI} !^/content [NC]
   RewriteRule ^/(.+)\.html$ /$1 [R=301,L]
###### Dispatcher Filter

Key function of filter:
* Security
* Caching
* Forwarding
Components of filter:
* Rule type
* Pattern
* Additional parameters
Rule Type:
* Allow
* Deny
* Cache
* Forward

```
/0063 { /type "allow" /selectors "aem-tutorial" /path "/content/*" /extension "txt" }
```


###### Dispatcher vhost
A Virtual Host (vhost) in the AEM Dispatcher is a configuration that maps a specific domain name or URL to an AEM website. It tells the Dispatcher which website should handle an incoming request. This allows multiple websites or domains to be served by the same Dispatcher.

A vhost is like a traffic controller. When a request comes for a domain (for example, [www.company1.com](http://www.company1.com/) or [www.company2.com](http://www.company2.com/)), the Dispatcher checks the vhost configuration and routes the request to the correct AEM website.

Real-world example:
[www.company1.com](http://www.company1.com/) → Company 1 AEM site
[www.company2.com](http://www.company2.com/) → Company 2 AEM site

Both websites can use the same Dispatcher, and the vhost decides which one should serve the request.