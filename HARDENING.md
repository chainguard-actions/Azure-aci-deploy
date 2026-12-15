<!-- markdownlint-disable -->

# Hardening Report: Azure--aci-deploy/v1.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **Azure--aci-deploy/v1.1** was hardened automatically. 0 finding(s) were identified and resolved across 1 iteration(s).

2 fix(es) carried forward from the previous harden were not re-applied: the harden agent left the files they point at as upstream has them. They are listed below, and the iteration notes say why.

## Carried Forward, Not Re-applied

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed lib/main.js without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/lib/main.js b/lib/main.js
index bf05dc0..ebaff9d 100644
--- a/lib/main.js
+++ b/lib/main.js
@@ -1,123 +1,123 @@
-"use strict";
-var __awaiter = (this && this.__awaiter) || function (thisArg, _arguments, P, generator) {
-    function adopt(value) { return value instanceof P ? value : new P(function (resolve) { resolve(value); }); }
-    return new (P || (P = Promise))(function (resolve, reject) {
-        function fulfilled(value) { try { step(generator.next(value)); } catch (e) { reject(e); } }
-        function rejected(value) { try { step(generator["throw"](value)); } catch (e) { reject(e); } }
-        function step(result) { result.done ? resolve(result.value) : adopt(result.value).then(fulfilled, rejected); }
-        step((generator = generator.apply(thisArg, _arguments || [])).next());
-    });
-};
-var __importStar = (this && this.__importStar) || function (mod) {
-    if (mod && mod.__esModule) return mod;
-    var result = {};
-    if (mod != null) for (var k in mod) if (Object.hasOwnProperty.call(mod, k)) result[k] = mod[k];
-    result["default"] = mod;
-    return result;
-};
-Object.defineProperty(exports, "__esModule", { value: true });
-const core = __importStar(require("@actions/core"));
-const crypto = __importStar(require("crypto"));
-const AuthorizerFactory_1 = require("azure-actions-webclient/AuthorizerFactory");
-const arm_containerinstance_1 = require("@azure/arm-containerinstance");
-const ms_rest_js_1 = require("@azure/ms-rest-js");
-const taskparameters_1 = require("./taskparameters");
-var prefix = !!process.env.AZURE_HTTP_USER_AGENT ? `${process.env.AZURE_HTTP_USER_AGENT}` : "";
-function main() {
-    var _a;
-    return __awaiter(this, void 0, void 0, function* () {
-        try {
-            // Set user agent variable
-            let usrAgentRepo = crypto.createHash('sha256').update(`${process.env.GITHUB_REPOSITORY}`).digest('hex');
-            let actionName = 'DeployAzureContainerInstance';
-            let userAgentString = (!!prefix ? `${prefix}+` : '') + `GITHUBACTIONS_${actionName}_${usrAgentRepo}`;
-            core.exportVariable('AZURE_HTTP_USER_AGENT', userAgentString);
-            let endpoint = yield AuthorizerFactory_1.AuthorizerFactory.getAuthorizer();
-            var taskParams = taskparameters_1.TaskParameters.getTaskParams(endpoint);
-            let bearerToken = yield endpoint.getToken();
-            let creds = new ms_rest_js_1.TokenCredentials(bearerToken);
-            core.debug("Predeployment Steps Started");
-            const client = new arm_containerinstance_1.ContainerInstanceManagementClient(creds, taskParams.subscriptionId);
-            core.debug("Deployment Step Started");
-            let containerGroupInstance = {
-                "location": taskParams.location,
-                "containers": [
-                    {
-                        "name": taskParams.containerName,
-                        "command": taskParams.commandLine,
-                        "environmentVariables": taskParams.environmentVariables,
-                        "image": taskParams.image,
-                        "ports": taskParams.ports,
-                        "resources": getResources(taskParams),
-                        "volumeMounts": taskParams.volumeMounts
-                    }
-                ],
-                "imageRegistryCredentials": taskParams.registryUsername ? [{ "server": taskParams.registryLoginServer, "username": taskParams.registryUsername, "password": taskParams.registryPassword }] : [],
-                "ipAddress": {
-                    "ports": getPorts(taskParams),
-                    "type": taskParams.ipAddress,
-                    "dnsNameLabel": taskParams.dnsNameLabel
-                },
-                "diagnostics": taskParams.diagnostics,
-                "volumes": taskParams.volumes,
-                "osType": taskParams.osType,
-                "restartPolicy": taskParams.restartPolicy,
-                "type": "Microsoft.ContainerInstance/containerGr
... (truncated)
```

Locations:

- `lib/main.js`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed lib/taskparameters.js without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/lib/taskparameters.js b/lib/taskparameters.js
index aa8cc2b..5a7b311 100644
--- a/lib/taskparameters.js
+++ b/lib/taskparameters.js
@@ -1,280 +1,280 @@
-"use strict";
-var __importStar = (this && this.__importStar) || function (mod) {
-    if (mod && mod.__esModule) return mod;
-    var result = {};
-    if (mod != null) for (var k in mod) if (Object.hasOwnProperty.call(mod, k)) result[k] = mod[k];
-    result["default"] = mod;
-    return result;
-};
-Object.defineProperty(exports, "__esModule", { value: true });
-const core = __importStar(require("@actions/core"));
-class TaskParameters {
-    constructor(endpoint) {
-        this._endpoint = endpoint;
-        this._subscriptionId = endpoint.subscriptionID;
-        this._resourceGroup = core.getInput('resource-group', { required: true });
-        this._commandLine = [];
-        let commandLine = core.getInput("command-line");
-        if (commandLine) {
-            commandLine.split(' ').forEach((command) => {
-                this._commandLine.push(command);
-            });
-        }
-        this._cpu = parseFloat(core.getInput('cpu'));
-        this._dnsNameLabel = core.getInput('dns-name-label', { required: true });
-        this._diagnostics = {};
-        let logType = core.getInput('log-type');
-        let logAnalyticsWorkspace = core.getInput('log-analytics-workspace');
-        let logAnalyticsWorkspaceKey = core.getInput('log-analytics-workspace-key');
-        this._getDiagnostics(logAnalyticsWorkspace, logAnalyticsWorkspaceKey, logType);
-        let environmentVariables = core.getInput('environment-variables');
-        let secureEnvironmentVariables = core.getInput('secure-environment-variables');
-        this._environmentVariables = [];
-        this._getEnvironmentVariables(environmentVariables, secureEnvironmentVariables);
-        let gpuCount = core.getInput('gpu-count');
-        let gpuSku = core.getInput('gpu-sku');
-        if (gpuSku && !gpuCount) {
-            throw Error("You need to specify the count of GPU Resources with the SKU!");
-        }
-        else {
-            if (gpuCount && !gpuSku) {
-                throw Error("GPU SKU is not specified for the count. Please provide the `gpu-sku` parameter");
-            }
-            this._gpuCount = parseInt(gpuCount);
-            this._gpuSKU = (gpuSku == 'K80') ? 'K80' : (gpuSku == 'P100' ? 'P100' : 'V100');
-        }
-        this._image = core.getInput('image', { required: true });
-        let ipAddress = core.getInput('ip-address');
-        if (ipAddress != "Public" && "Private") {
-            throw Error('The Value of IP Address must be either Public or Private');
-        }
-        else {
-            this._ipAddress = (ipAddress == 'Public') ? 'Public' : 'Private';
-        }
-        this._location = core.getInput('location', { required: true });
-        this._memory = parseFloat(core.getInput('memory'));
-        this._containerName = core.getInput('name', { required: true });
-        let osType = core.getInput('os-type');
-        if (["Linux", "Windows"].includes(osType) == false) {
-            throw Error(`The Value of OS Type must be either Linux or Windows only - got ${osType}!`);
-        }
-        else {
-            this._osType = (osType == 'Linux') ? 'Linux' : 'Windows';
-        }
-        let ports = core.getInput('ports');
-        this._ports = [];
-        this._getPorts(ports);
-        let protocol = core.getInput('protocol');
-        if (protocol != "TCP" && "UDP") {
-            throw Error("The Network Protocol can only be TCP or UDP");
-        }
-        else {
-            this._protocol = protocol == "TCP" ? 'TCP' : 'UDP';
-        }
-        this._registryLoginServer = core.getInput('registry-login-server');
-        if (!this._registryLoginServer) {
-            // If the user doesn't give registry login server and the registry is ACR
-            let imageList = this._registryLoginServer.split('/');
-            if (imageList[0].indexOf('azure
... (truncated)
```

Locations:

- `lib/taskparameters.js`

## Iteration Notes

### Iteration 1

**Notes:**

I made no changes. Both 'prior-fix' findings (lib/main.js and lib/taskparameters.js) point at a previous patch that only converted line endings from CRLF to LF. Comparing the removed and added lines shows the code is otherwise identical, with no change to logic, inputs or outputs. There was no security fix in it to re-apply, so I left both files as upstream has them.

