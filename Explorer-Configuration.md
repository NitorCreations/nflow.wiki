# Table of Contents

* [Deployment guidelines](#deployment-guidelines)
* [Configuration options (`config.js`) for `nflow-explorer-ng`](#configuration-options-explorer-ng)
* [Configuration options (`config.js`) for `nflow-explorer`](#configuration-options-explorer)
* [Environment specific configuration](#environment-specific-configuration)
* [Setting return URL](#setting-return-url)

# <a name="deployment-guidelines"></a>Deployment guidelines

nFlow Explorer is a single page web application, so it can be deployed to any web server. Starting from nFlow 8.x.x, there are two Explorer implementations:

1. [`nflow-explorer-ng`](https://github.com/NitorCreations/nflow/blob/master/nflow-explorer-ng): new Explorer that will have the new features. Implemented using maintained Javascript-libraries such as ReactJS.
2. [`nflow-explorer`](https://github.com/NitorCreations/nflow/blob/master/nflow-explorer): deprecated Explorer that will be removed in nFlow 9. Implemented using legacy Javascript-libraries such as AngularJS.

Typically nFlow Explorer is embedded as a library (through Maven dependency) in the application that uses nFlow backend components (engine and REST API). See examples for unpacking the library inside the application using [Maven](https://github.com/NitorCreations/nflow/blob/master/nflow-examples/spring-boot/full-stack/maven/pom.xml) or [Gradle](https://github.com/NitorCreations/nflow/blob/master/nflow-examples/spring-boot/full-stack/gradle/build.gradle).

Regardless of where the library is deployed, you need override some properties in `config.js`. At minimum, you need to configure the endpoint for your nFlow REST API. 

In Spring Boot -application you can just copy & paste the default `config.js` ([nflow-explorer](https://github.com/NitorCreations/nflow/blob/master/nflow-explorer/src/config.js) | [nflow-explorer-ng](https://github.com/NitorCreations/nflow/blob/master/nflow-explorer-ng/public/config.js)) to `src/main/resources/static/explorer/config.js` file under your application, and make your custom configuration there. This file will override the default `config.js` that is unpacked from the library dependency.

# <a name="configuration-options-explorer-ng"></a>Configuration options (`config.js`) for `nflow-explorer-ng`

<table>
  <tr>
    <th>Property name</th>
    <th>Description</th>
    <th>Required</th>
    <th>Example value</th>
  </tr>
  <tr>
    <td>
      <code>nflowEndpoints</code>-array
    </td>
    <td>
      Defines nFlow REST API endpoints for the Explorer, see <a href="https://github.com/NitorCreations/nflow/blob/master/nflow-explorer-ng/public/config.js#L25"><code>config.js</code></a> for more details.
    </td>
    <td>
      X
    </td>
    <td>
<pre>[
  {
    id: 'localhost',
    title: 'local nflow instance',
    apiUrl: 'http://localhost:7500/nflow/api',
    docUrl: 'http://localhost:7500/nflow/ui/doc/'
  },
  {
    id: 'nbank',
    title: 'nBank at nflow.io',
    apiUrl: 'https://bank.nflow.io/nflow/api',
    docUrl: 'https://bank.nflow.io/nflow/ui/doc/'
  },
]</pre>
    </td>
  </tr>
  <tr>
    <td>
      <code>refreshSeconds</code>
    </td>
    <td>Controls how often data is polled from the selected nFlow REST API, when an automatically refreshing UI element is displayed (e.g. active executors list)
    </td>
    <td>
     X
    </td>
    <td>
<pre>60</pre>
  </tr>
  <tr>
    <td>
      <code>customInstanceContent</code>
    </td>
    <td>
Generate custom content for workflow instance details page (between workflow instance properties table and state transition graph). Optional function that returns either a string or a Promise that resolves to a string. The string is added to the page DOM.
    </td>
    <td>
    </td>
    <td>
To create links to external, which contain additional data about the workflow. Example:<pre>function(definition, workflow, parentWorkflow, childWorkflows) {
  return '&lt;a href="https://cms.service.com/content/' + workflow.businessKey + '"&gt;Open CMS&lt;/a&gt;'
}</pre>
Fetch additional data from external systems and display it in the in nFlow Explorer UI. Example:
<pre>function(definition, workflow, parentWorkflow, childWorkflows) {
  return fetch('https://api.service.com/content/' + workflow.businessKey)
    .then(result => {
      return result.json()
        .then(data => data.contentTitle)
    })
}</pre>
  </tr>
  <tr>
    <td>
      <code>customDefinitionContent</code>
    </td>
    <td>
Generate custom content for workflow definition details page. Optional function that returns either a string or a Promise
that resolves to a string. The string is added to the page DOM. See <code>customInstanceContent</code> for usage pattern examples, though note that the method signature differs.
    </td>
    <td>
    </td>
    <td>
<pre>function(definition) {
  return 'mycontent';
};</pre>
    </td>
  </tr>
  <tr>
    <td>
      <code>htmlTitle</code>
    </td>
    <td>
Replaces HTML page title by given string. 
    </td>
    <td>
    </td>
    <td>
<code>My Explorer title in browser</code>
    </td>
  </tr>
  <tr>
    <td>
      <code>nflowLogoFile</code>
    </td>
    <td>
Replaces nFlow logo in header by image in given location (URL or relative path)
    </td>
    <td>
    </td>
    <td>
<code>/nflow/imagepath/mylogo.png</code>
    </td>
  </tr>
  <tr>
    <td>
      <code>searchResultColumns</code>
    </td>
    <td>
Customizes columns shown in workflow instance search, see <a href="https://github.com/NitorCreations/nflow/blob/master/nflow-explorer-ng/public/config.js#L25"><code>config.js</code></a> for more details.
    </td>
    <td>
    </td>
    <td>
<pre>[
  {
    field: 'businessKey',
    label: 'Business key'
  },
  {
    field: 'stateVariables.cron',
    label: 'CRON'
  },
  {
    field: 'nextActivation',
    label: 'Next activation',
    type: 'timestamp'
  }
]</pre>
    </td>
  </tr>
</table>

# <a name="configuration-options-explorer"></a>Configuration options (`config.js`) for `nflow-explorer`

<table>
  <tr>
    <th>Property name</th>
    <th>Description</th>
    <th>Required</th>
    <th>Example value</th>
  </tr>
  <tr>
    <td>
      <code>nflowUrl</code>
    </td>
    <td>
      nFlow REST API endpoint. Applicable if you have only one nFlow REST API. <b>Deprecated</b>, prefer using <code>nflowEndpoints</code> instead.<br/><b>Hint:</b> Use relative path (e.g. <code>/rest/nflow</code>) instead of absolute path (e.g. <code>https://server.com/rest/nflow</code>) for environment agnostic path, if nFlow Explorer and REST API are deployed in the same application.
    </td>
    <td>
    </td>
    <td>
      <code>http://localhost:7500/nflow/api</code>
    </td>
  </tr>
  <tr>
    <td>
      <code>nflowApiDocs</code>
    </td>
    <td>
      nFlow Swagger UI endpoint. Applicable if you have only one nFlow REST API. <b>Deprecated</b>, prefer using <code>nflowEndpoints</code> instead.
    </td>
    <td>
    </td>
    <td>
      <code>http://localhost:7500/nflow/ui/doc/</code>
    </td>
  </tr>
  <tr>
    <td>
      <code>withCredentials</code>
    </td>
    <td>When true (defaults to false), the credentials used for loading nFlow Explorer are used for nFlow REST API calls. Applicable if you have only one nFlow REST API. <b>Deprecated</b>, prefer using <code>nflowEndpoints</code> instead.
    </td>
    <td>
    </td>
    <td>
      <code>true</code>
    </td>
  </tr>
  <tr>
    <td>
      <code>nflowEndpoints</code>-array
    </td>
    <td>
      The preferred way of definition nFlow REST API endpoints. Each endpoint is assigned <code>apiUrl</code> (see <code>nflowUrl</code>), <code>docUrl</code> (see <code>nflowApiDocs</code>), <code>withCredentials</code>, <code>id</code> (any unique string) and <code>title</code> (human readable label for nFlow deployment behind the <code>apiUrl</code>). If there's more than 1 elements in the array, an endpoint selection-box is shown in the Explorer top navigation bar.
    </td>
    <td>
      X
    </td>
    <td>
<pre>[
  {
    id: 'localhost',
    title: 'local nflow instance',
    apiUrl: 'http://localhost:7500/nflow/api',
    docUrl: 'http://localhost:7500/nflow/ui/doc/'
  },
  {
    id: 'nbank',
    title: 'nBank at nflow.io',
    apiUrl: 'https://bank.nflow.io/nflow/api',
    docUrl: 'https://bank.nflow.io/nflow/ui/doc/'
  },
]</pre>
    </td>
  </tr>
  <tr>
    <td>
      <code>radiator</code>
    </td>
    <td>
      Configuration for polling nFlow REST API for updates. <code>pollPeriod</code> controls how often data is polled (in seconds). <code>maxHistorySize</code> controls how many historical statistics data points are saved in browser memory (used for drawing radiator graphs).
    </td>
    <td>
     X
    </td>
    <td>
<pre>{
  pollPeriod: 15,
  maxHistorySize: 10000
}</pre>
  </tr>
  <tr>
    <td>
      <code>customInstanceContent</code>
    </td>
    <td>
Generate custom content for workflow instance details page (between workflow instance properties table and state transition graph). Optional function that returns either a string or a Promise that resolves to a string. The string is added to the page DOM.
    </td>
    <td>
    </td>
    <td>
To create links to external, which contain additional data about the workflow. Example:<pre>function(definition, workflow, parentWorkflow, childWorkflows) {
  return '&lt;a href="https://cms.service.com/content/' + workflow.businessKey + '"&gt;Open CMS&lt;/a&gt;'
}</pre>
Fetch additional data from external systems and display it in the in nFlow Explorer UI. Example:
<pre>function(definition, workflow, parentWorkflow, childWorkflows) {
  return fetch('https://api.service.com/content/' + workflow.businessKey)
    .then(result => {
      return result.json()
        .then(data => data.contentTitle)
    })
}</pre>
  </tr>
  <tr>
    <td>
      <code>customDefinitionContent</code>
    </td>
    <td>
Generate custom content for workflow definition details page. Optional function that returns either a string or a Promise
that resolves to a string. The string is added to the page DOM. See <code>customInstanceContent</code> for usage pattern examples, though note that the method signature differs.
    </td>
    <td>
    </td>
    <td>
<pre>function(definition) {
  return 'mycontent';
};</pre>
    </td>
  </tr>
  <tr>
    <td>
      <code>htmlTitle</code>
    </td>
    <td>
Replaces HTML page title by given string. 
    </td>
    <td>
    </td>
    <td>
<code>My Explorer title in browser</code>
    </td>
  </tr>
  <tr>
    <td>
      <code>nflowLogoFile</code>
    </td>
    <td>
Replaces nFlow logo in header by image in given location (URL or relative path)
    </td>
    <td>
    </td>
    <td>
<code>/nflow/imagepath/mylogo.png</code>
    </td>
  </tr>
  <tr>
    <td>
      <code>hideFooter</code>
    </td>
    <td>
When true, hides the sticky footer with copyright.
    </td>
    <td>
    </td>
    <td>
<code>true</code
    </td>
  </tr>
  <tr>
    <td>
      <code>searchResultColumns</code>
    </td>
    <td>
Customizes columns shown in workflow instance search. The configuration in example shows workflow id and type (which are always first columns by default) followed by business key, state variable "cron" and next activation. The default column configuration and column names are listed <a href="https://github.com/NitorCreations/nflow/blob/master/nflow-explorer/src/app/search/searchResult.js#L28">here</a>. As in example, you can refer to values in workflow instance state variables by prefixing the variable name by <code>stateVariables.</code>.
    </td>
    <td>
    </td>
    <td>
<pre>[
  {
    field: 'businessKey',
    label: 'Business key'
  },
  {
    field: 'stateVariables.cron',
    label: 'CRON'
  },
  {
    field: 'nextActivation',
    label: 'Next activation',
    type: 'timestamp'
  }
]</pre>
    </td>
  </tr>
  <tr>
    <td>
      <code>adal</code>
    </td>
    <td>
      Configuration for Azure AD authentication. See <a href="https://github.com/AzureAD/azure-activedirectory-library-for-js">azure-activedirectory-library-for-js</a>-repository for more details. Note that you also need to equip your nFlow REST API endpoints with Azure AD authentication filter. The properties are documented <a href="https://github.com/AzureAD/azure-activedirectory-library-for-js/wiki/Config-authentication-context#configurable-options">here</a>)
    </td>
    <td>
    </td>
    <td>
<pre>{
  requireADLogin: false,
  instance: 'https://login.microsoftonline.com/',
  tenant: 'Enter_your_tenant_name_here_e.g._contoso.onmicrosoft.com',
  clientId: 'Enter_your_client_ID_here_e.g._e9a5a8b6-8af7-4719-9821-0deef255f68e',
  popUp: false
}
</pre>
    </td>
  </tr>
</table>

# <a name="environment-specific-configuration"></a>Environment specific configuration

If your nFlow Explorer configuration contains environment (e.g. development, test, production) specific values, you need a different `config.js` file for each environment. The method for achieving this depends on your environment.

If you're embedding nFlow as a library in your application as described earlier, you can threat `config.js` as a template that is read and modified by a Java Servlet with environment specific properties. The code examples below enable configuring environment specific Azure AD client IDs, but the same approach works for any other properties as well.

*YourConfiguration.java*
```
@Bean
public ServletRegistrationBean<NflowExplorerConfigServlet> nflowExplorerConfig() {
  return new ServletRegistrationBean<NflowExplorerConfigServlet>(new NflowExplorerConfigServlet(env), "/explorer/config.js");
}

public static class NflowExplorerConfigServlet extends HttpServlet {
  private static final long serialVersionUID = 1L;
  private final boolean securityDisabled;
  private final String aadClientId;

  public NflowExplorerConfigServlet(Environment env) {
    securityDisabled = env.getProperty("security.disable", Boolean.class, false);
    aadClientId = env.getRequiredProperty("azure.activedirectory.client-id");
  }

  @Override
  public void doGet(HttpServletRequest request, HttpServletResponse response) throws IOException {
    ClassPathResource cpr = new ClassPathResource("static/explorer/config.js");
    String config = IOUtils.toString(cpr.getInputStream(), StandardCharsets.UTF_8.name());
    if (securityDisabled) {
      config = config.replace("REQUIRE-AAD-LOGIN", "false");
    } else {
      config = config
        .replace("REQUIRE-AAD-LOGIN", "true")
        .replace("AAD-CLIENT-ID", aadClientId);
    }
    IOUtils.write(config, response.getOutputStream(), response.getCharacterEncoding());
  }
}
```

*config.js*
```
var Config = function () {
  this.nflowEndpoints = [
    {
      id: 'yourApi',
      title: 'Your API',
      apiUrl: '/rest'
    }
  ];

  this.adal = {
    requireADLogin: REQUIRE-AAD-LOGIN,
    instance: 'https://login.microsoftonline.com/',
    tenant: 'a123abca-1ab2-1234-1ab0-1abc13abc323',
    clientId: 'AAD-CLIENT-ID',
      popUp: false,
      anonymousEndpoints: ['html']
  };

  this.radiator = {
    // poll period in seconds
    pollPeriod: 15,
    // max number of items to keep in memory
    maxHistorySize: 10000
  };
};
```

# <a name="setting-return-url"></a>Setting return URL

Explorer supports setting return URL back to your web application by default. This is useful, if you e.g. know in your application which workflow is processing your business object and want provide a link from your UI to Explorer and back. The return link is shown in the uppermost right corner of Explorer.

Query parameter `returnUrlLabel` controls the label shown in the return link and `returnUrl` the actual return URL. Working example:

https://bank.nflow.io/nflow/ui/explorer/index.html?returnUrlLabel=Return%20to%20application%20X&returnUrl=https://www.yoursite.com#!/workflow/1