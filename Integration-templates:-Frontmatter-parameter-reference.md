This serves as a reference for the Frontmatter parameters found in integration templates:

- [SaaS integration template](https://github.com/stitchdata/docs/blob/master/_templates/integration-saas.md)
- [Database integration template](https://github.com/stitchdata/docs/blob/master/_templates/integration-database.md)
- [Webhook integration template](https://github.com/stitchdata/docs/blob/master/_templates/integration-webhook.md)

Instructions for using the templates **can be found here**. (soon!)

Each template is grouped into sections to make parameters easier to find. These sections and the parameters they contain are described below.

- [Page and formatting](#page-and-formatting)
- [Integration details](#integration-details)
- [Stitch details](#stitch-details)
   - [Webhook-specific parameters](#webhook-specific-parameters)
- [Stitch support details](#stitch-supports-for-database-integrations)
- [Setup requirements](#setup-instructions-requirements)
- [Content section types](#content-section-types)
   - [Content sections](#content-sections) 

***

### Page and formatting 

These parameters control the layout and formatting used on the page.

<table width="100%; fixed" valign="top">
<tr>
<td>
<strong>Parameter</strong>
</td>
<td>
<strong>Description</strong>
</td>
</tr>
<tr>
<td>
title
</td>
<td>
<p>The title of the page, typically the name of the integration.</p>
<p><strong>Example values:</strong></p>
<ul>
<li><code>GitHub</code></li>
<li><code>Facebook Ads</code></li>
</ul>
</td>
</tr>
<tr>
<td>
permalink
</td>
<td>
<p>The page’s permalink value, used to generate its final URL.</p>
<p><strong>Must be one of the following:</strong></p>
<ul>
<li><code>/integrations/saas/{integration-name}</code></li>
<li><code>/integrations/databases/{integration-name}</code></li>
<li><code>/integrations/webhooks/{integration-name}</code></li>
</ul>
</td>
</tr>
<tr>
<td>
tags
</td>
<td>
<p>The applicable tag for the doc. <strong>Do not change the value in this field.</strong></p>
<p><strong>Must be one of the following:</strong></p>
<ul>
<li><code>[saas_integrations]</code></li>
<li><code>[database_integrations]</code></li>
<li><code>[stitch_webhooks]</code></li>
</ul>
</td>
</tr>
<tr>
<td>
keywords
</td>
<td>
<p>Relevant keywords that could be used to search for the doc in a search engine.</p>
</td>
</tr>
<tr>
<td>
layout
</td>
<td>
<p>The name of the layout (in <code class="highlighter-rouge">/_layouts</code>) the page should use. This will usually be set to <code class="highlighter-rouge">singer</code>.</p>
</td>
</tr>
</table>

***

### Integration details

High-level details about the integration, including who developed it, its name, its repo, etc.

<table width="100%; fixed" valign="top">
<tr>
<td>
<strong>Parameter</strong>
</td>
<td>
<strong>Description</strong>
</td>
</tr>
<tr>
<td>
name
</td>
<td>
<p>The name of the integration, in lowercase. Spaces should be replaced with underscores (<code class="highlighter-rouge">_</code>); periods (<code class="highlighter-rouge">.</code>) should be removed.</p>
<p><strong>Example values:</strong></p>
<ul>
<li><code>google_adwords</code></li>
<li><code>mysql</code></li>
<li><code>closeio</code></li>
</ul>
</td>
</tr>
<tr>
<td>
display_name
</td>
<td>
<p>The display name of the integration. The integration’s name should match how the provider uses it, including capitalization, punctuation, etc.</p>
<p><strong>Example values:</strong></p>
<ul>
<li><code>Google AdWords</code></li>
<li><code>MySQL</code></li>
<li><code>Close.io</code></li>
</ul>
</td>
</tr>
<tr>
<td>
singer
</td>
<td>
<p>If <code class="highlighter-rouge">true</code>, the integration is a Singer integration.</p>
</td>
</tr>
<tr>
<td>
author
</td>
<td>
<p>The name of the person/company who created the integration.</p>
<p><strong>Example values:</strong></p>
<ul>
<li><code>Stitch</code></li>
<li><code>Fishtown Analytics</code></li>
</ul>
</td>
</tr>
<tr>
<td>
author-url
</td>
<td>
<p>The website URL of the person/company who created the integration.</p>
<p><strong>Example values:</strong></p>
<ul>
<li><code>https://www.stitchdata.com</code></li>
</ul>
</td>
</tr>
<tr>
<td>
repo-url
</td>
<td>
<p>If this is a Singer integration, the URL of the integration’s Singer GitHub repository.</p>
<p><strong>Example values:</strong></p>
<ul>
<li><code>https://www.github.com/singer-io/tap-{integration-name}</code></li>
<li><code>https://www.github.com/singer-io/tap-hubspot</code></li>
<li><code>https://www.github.com/singer-io/tap-mysql</code></li>
</ul>
</td>
</tr>
<tr>
<td>
port
</td>
<td>
<p><strong>Applicable only to database integrations.</strong> The database’s default port.</p>
<p><strong>Example values:</strong></p>
<ul>
<li><code>3306</code></li>
<li><code>5432</code></li>
</ul>
</td>
</tr>
<tr>
<td>
db-type
</td>
<td>
<p>The type of database backing the integration. For example: MariaDB is powered by MySQL.</p>
<p><strong>Must be one of the following:</strong></p>
<ul>
<li><code>azure</code></li>
<li><code>mongo</code></li>
<li><code>mssql</code></li>
<li><code>mysql</code></li>
<li><code>postgres</code></li>
<li><code>rds</code></li>
</ul>
</td>
</tr>
</table>

***

### Stitch details

Details about how the integration works within the Stitch application.

**Note:** There are a few parameters that are [specific to webhook integrations](#webhook-specific-parameters).

<table width="100%; fixed" valign="top">
<tr>
<td>
<strong>Parameter</strong>
</td>
<td>
<strong>Description</strong>
</td>
</tr>
<tr>
<td>
status
</td>
<td>
<p>The release status of the integration.</p>
<p><strong>Must be one of the following:</strong></p>
<ul>
<li><code>Closed Beta</code></li>
<li><code>Open Beta</code></li>
<li><code>Released</code></li>
<li><code>Deprecated</code></li>
</ul>
</td>
</tr>
<tr>
<td>
certified
</td>
<td>
<p>If <code class="highlighter-rouge">true</code>, the integration is Stitch-certified and will be officially supported by the Stitch team. Otherwise, the integration is a Community integration and will be supported by the Singer community.</p>
</td>
</tr>
<tr>
<td>
historical
</td>
<td>
<p>The default historical replication period for the integration.</p>
<p><strong>Note</strong>: For webhook integrations, this must be <code class="highlighter-rouge">Webhook</code>.</p>
<p><strong>Example values:</strong></p>
<ul>
<li><code>28 days</code></li>
<li><code>1 year</code></li>
<li><code>Webhook</code></li>
</ul>
</td>
</tr>
<tr>
<td>
frequency
</td>
<td>
<p>The default Replication Frequency for the integration.</p>
<p><strong>Note</strong>: For webhook integrations, this must be <code class="highlighter-rouge">Continuous</code>.</p>
<p><strong>Example values:</strong></p>
<ul>
<li><code>30 minutes</code></li>
<li><code>one hour</code></li>
<li><code>six hours</code></li>
<li><code>Continuous</code></li>
</ul>
</td>
</tr>
<tr>
<td>
tier
</td>
<td>
<p>The type of Stitch subscription plan required to use the integration.</p>
<p><strong>Must be one of the following:</strong></p>
<ul>
<li><code>Free</code></li>
<li><code>Premium</code></li>
</ul>
</td>
</tr>
<tr>
<td>
status-url
</td>
<td>
<p>If available, the website URL to the integration provider’s status page.</p>
</td>
</tr>
<tr>
<td>
icon
</td>
<td>
<p>The file location of the <code class="highlighter-rouge">.svg</code> version of the integration’s logo, formatted as:</p>
<p><code class="highlighter-rouge">/images/integrations/icons/{integration-name}.svg</code></p>
</td>
</tr>
<tr>
<td>
whitelist.tables
</td>
<td>
<p>If <code class="highlighter-rouge">true</code>, users can set individual tables to replicate in Stitch.</p>
</td>
</tr>
<tr>
<td>
whitelist.columns
</td>
<td>
<p>If <code class="highlighter-rouge">true</code>, users can track individual columns on selected tables for replication in Stitch.</p>
</td>
</tr>
<tr>
<td>
attribution-window
</td>
<td>
<p>The default period of time Stitch uses as an attribution window to replicate data. Facebook Ads, Bing Ads, Google Analytics, etc. use attribution windows.</p>
<p><strong>Example values:</strong></p>
<ul>
<li><code>28 days</code></li>
<li><code>15 days</code></li>
<li><code>1 day</code></li>
</ul>
</td>
</tr>
<tr>
<td>
attribution-is-configurable
</td>
<td>
<p>If <code class="highlighter-rouge">true</code>, users can configure the integration’s attribution window in the Stitch app.</p>
</td>
</tr>
</table>


#### Webhook-specific parameters

The following parameters are specific to webhook integrations:

<table width="100%; fixed" valign="top">
<tr>
<td>
<strong>Parameter</strong>
</td>
<td>
<strong>Description</strong>
</td>
</tr>
<tr>
<td>
branded
</td>
<td>
<p><strong>Applicable only to webhook integrations.</strong> If <code class="highlighter-rouge">true</code>, this is a ‘branded’ integration. This will be <code class="highlighter-rouge">true</code> for the majority of webhook integrations.</p>
</td>
</tr>
<tr>
<td>
primary-key.defined
</td>
<td>
<p><strong>Applicable only to webhook integrations.</strong> If Stitch hard-codes a primary key for the integration, enter <code class="highlighter-rouge">true</code>. Otherwise, leave as <code class="highlighter-rouge">false</code>.</p>
</td>
</tr>
<tr>
<td>
primary-key.field
</td>
<td>
<p><strong>Applicable only to webhook integrations.</strong> If Stitch hard-codes a primary key for the integration (<code class="highlighter-rouge">primary-key.defined: true</code>), enter the name of the primary key column.</p>
</td>
</tr>
</table>

***

### Stitch supports (for database integrations)

**Applicable to database integrations only.** Details about Stitch’s support for the database integration.

<table width="100%; fixed" valign="top">
<tr>
<td>
<strong>Parameter</strong>
</td>
<td>
<strong>Description</strong>
</td>
</tr>
<tr>
<td>
versions
</td>
<td>
<p>If Stitch supports only certain versions of the database, enter them into this field. The version should be identical to whatever the provider uses. For example: If a version is called <code class="highlighter-rouge">5.7.1A</code>, then <code class="highlighter-rouge">5.7.1A</code> should entered into this field.</p>
<p><strong>Example values:</strong></p>
<ul>
<li><code>9.3</code></li>
<li><code>7+</code></li>
</ul>
</td>
</tr>
<tr>
<td>
ssh
</td>
<td>
<p>If <code class="highlighter-rouge">true</code>, Stitch supports SSH connections for the database integration.</p>
</td>
</tr>
<tr>
<td>
ssl
</td>
<td>
<p>If <code class="highlighter-rouge">true</code>, Stitch supports SSL connections for the database integration.</p>
</td>
</tr>
<tr>
<td>
sync-views
</td>
<td>
<p>If <code class="highlighter-rouge">true</code>, Stitch supports replicating data from database views for the database integration.</p>
</td>
</tr>
</table>

***

### Setup instructions: Requirements

The requirements for setting up and successfully connecting an integration to Stitch.

<table width="100%; fixed" valign="top">
<tr>
<td>
<strong>Parameter</strong>
</td>
<td>
<strong>Description</strong>
</td>
</tr>
<tr>
<td>
requirements-list
</td>
<td>
<p>The prerequisites for setting up the integration in Stitch. Markdown may be used to write the content in this field. If needed, HTML will also work.</p>

<p>This is formatted as a list, with an <code class="highlighter-rouge">- item:</code> parameter underneath <code class="highlighter-rouge">requirements-list</code> for each individual requirement. For example:</p>

<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>requirements-list:
  - item: "**Admin permissions in JIRA**. This is required to connect to JIRA."
  - item: "**A special JIRA account.** Because they said so."
</code></pre></div></div>
</td>
</tr>
</table>

***

<h2 id="content-section-types">Content section types</h2>

<p>An integration doc consists of three content sections:</p>

<ul>
  <li>Connecting the integration</li>
  <li>Replication details</li>
  <li>Schema details</li>
</ul>

<p>Each of these sections are created from content that lives in the corresponding Frontmatter list, outlined in the table below.</p>

<p>All sections take the same parameters, outlined in the <a href="#content-sections">Content sections</a> section.</p>

<table width="100%; fixed" valign="top">
<tr>
<td>
<strong>Parameter</strong>
</td>
<td>
<strong>Description</strong>
</td>
</tr>
<tr>
<td>
setup-steps
</td>
<td>
<p>The instructions for setting up the integration in Stitch. The content in this section creates the <strong>Connecting {integration-name}</strong> section in the integration’s doc.</p>
</td>
</tr>
<tr>
<td>
replication-sections
</td>
<td>
<p>Pertinent information about how Stitch replicates data from the integration. The content in this section creates the <strong>{integration-name} Replication</strong> section in the integration’s doc.</p>

<p>For example: Integration attribution windows, API rate limit information, etc.</p>
</td>
</tr>
<tr>
<td>
schema-sections
</td>
<td>
<p>Pertinent information about using the loaded data. The content in this section creates the <strong>{integration-name} Schema</strong> section in the integration’s doc.</p>

<p>For example: Dealing with UNIX timestamps, converting Google money fields, etc.</p>
</td>
</tr>
</table>

***

### Content sections

Each content section type takes the parameters listed below, which Jekyll then parses and renders into content. Formatting is the same regardless of the [content section type](#content-section-types) being used:

```
{content-section-type}:
  - title: "Select an attribution window"
    anchor: "select-attribution-window"
    content: |
      Do a thing
```

Using the appropriate layout [(Page and formatting, `layout`)](#page-and-formatting), Jekyll will then render the following output:

```
<h2 id="select-attribution-window">
  Select an attribution window
</h2>

<p>Do a thing</p>
```

<table width="100%; fixed" valign="top">
<tr>
<td>
<strong>Parameter</strong>
</td>
<td>
<strong>Description</strong>
</td>
</tr>
<tr>
<td>
title
</td>
<td>
<p>The title of the section.</p>
<p><strong>Example values:</strong></p>
<ul>
<li><code>Select an attribution window</code></li>
<li><code>Authorize Stitch to access Facebook Ads</code></li>
</ul>
</td>
</tr>
<tr>
<td>
anchor
</td>
<td>
<p>The value to be used as the anchor for section’s title.</p>

<p>For example: <code class="highlighter-rouge">select-attribution-window</code> will create the anchor <code class="highlighter-rouge">#select-attribution-window</code></p>
</td>
</tr>
<tr>
<td>
content
</td>
<td>
<p>The section content. Markdown may be used to write the content in this field. If needed, HTML will also work. Additionally, note that:</p>
<p><strong>For single lines of content</strong>, the copy must be enclosed in double quotes (<code class="highlighter-rouge">" "</code>). For example:</p>
<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>
  - title:
    anchor: 
    content: "Start content here."
</code></pre></div>
</div>

<p><strong>For content requiring line breaks</strong>:</p>
    <ul>
      <li>Add a pipe (<code class="highlighter-rouge">|</code>) just after <code class="highlighter-rouge">content:</code> to allow Jekyll to correctly parse the YAML,</li>
      <li>On the new line, indent two spaces, and</li>
      <li>
        <p>Begin writing the copy; don’t enclose in double quotes.</p>
</ul>

<p>For example:</p>

<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>
  - title:
    anchor:
    content: |
      Start content here.
</code></pre></div>        </div>
</td>
</tr>
<tr>
<td>
substeps
</td>
<td>
<p><strong>For setup instructions (<code class="highlighter-rouge">setup-steps</code>).</strong> If smaller steps make up completing a task, then <code class="highlighter-rouge">substeps</code> may be used. The <code class="highlighter-rouge">substeps</code> array requires the same parameters as its parent (<code class="highlighter-rouge">setup-steps</code>). For example:</p>

<div class="highlighter-rouge"><div class="highlight"><pre class="highlight"><code>setup-steps:
  - title: "Add Facebook Ads as a Stitch data source"
    anchor: "connect-to-stitch"
    description: "Last, you'll configure the FB settings in Stitch."
    substeps:
      - title: "Select an attribution window"
        anchor: "select-attribution-window"
        description: |
          Configure the attribution window with these steps:

          1. ...
          2. ...
</code></pre></div></div>
</td>
</tr>
</table>