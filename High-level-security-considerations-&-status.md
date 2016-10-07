
High level list of security related items and current status

## Integrated
* Client authentication via client certificates (tlsverify)
* Thumbprint validation of vSphere systems


## Unavailable
### vSphere
* Automated creation of RBAC constrained user for VCH operation
* Automated application of RBAC constraints to provided VCH operations user
* Throttling of vSphere control plane operations (DDoS potential)
* Automated installation of persistent firewall rules

### Virtual Container Host
* Authenticated access to vic-admin (logs and status, no control)
* Certificate revocation
* VCH credentials hidden from guest
* Mutual authentication between containerVMs and VCH applianceVM on the management network

### Registries
* Custom Certificate Authority bundles for validating private registries
* Image signature validation (JWS signature on images registry)
* Registry white & black lists

### Network
* Proxy support