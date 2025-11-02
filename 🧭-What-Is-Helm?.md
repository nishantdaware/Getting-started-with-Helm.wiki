<html>
<body>
<!--StartFragment--><h3>🧭 <strong>What Is Helm?</strong></h3>
<p>Helm is a <strong>package manager for Kubernetes</strong>, similar to:</p>
<ul>
<li><code>apt</code> for Debian</li>
<li><code>yum</code> for RPM</li>
<li><code>npm</code> for Node.js</li>
<li><code>pip</code> for Python</li>
<li><code>Maven</code> for Java</li>
</ul>
<p>In Kubernetes, packages are called <strong>charts</strong>, which are collections of YAML files defining Kubernetes resources.</p>
<hr>
<h3>⚙️ <strong>How Helm Works</strong></h3>
<ul>
<li>Instead of using <code>kubectl</code> for each object, you define a <strong>chart</strong>.</li>
<li>Helm uses the Kubernetes API to deploy these charts as <strong>releases</strong>.</li>
<li>Helm 3 stores release data as <strong>secrets</strong> in the same namespace as the release.</li>
</ul>
<hr>
<h3>🔄 <strong>Three-Way Merge in Helm 3</strong></h3>
<p>Helm 3 compares:</p>
<ol>
<li>Old chart</li>
<li>New chart</li>
<li>Live state</li>
</ol>
<p>This allows:</p>
<ul>
<li>Merging manual <code>kubectl</code> changes with chart updates</li>
<li>Preserving changes during upgrades or rollbacks</li>
</ul>
<hr>
<h3>🏷️ <strong>Namespaces</strong></h3>
<ul>
<li>Helm installs resources in the <strong>default namespace</strong> unless specified.</li>
<li>Release data is stored in the same namespace.</li>
</ul>
<hr>
<h3>🏗️ <strong>Helm 2 vs Helm 3</strong></h3>

























<div class="___i31lg00 f10pi13n f14t3ns0 f1nbblvp fat0sn4 f1ov4xf1 fekwl8i f1lmfglv f1oz7aqm f1abmfm4 f1w619qj f16h0jq8">
Feature | Helm 2 | Helm 3
-- | -- | --
Server Component | Tiller (uses gRPC) | None
Storage | ConfigMaps | Secrets
Security | Complex (RBAC, encryption) | Simpler (uses Kubernetes API directly)

</div>
<hr>
<h3>📦 <strong>Course Modules Overview</strong></h3>
<ol>
<li><strong>Building Helm Charts</strong> – Create and install charts</li>
<li><strong>Customizing Helm Templates</strong> – Make charts reusable</li>
<li><strong>Managing Dependencies</strong> – Handle chart dependencies</li>
<li><strong>Repositories</strong> – Store and retrieve charts</li></ol><!--EndFragment-->
</body>
</html>