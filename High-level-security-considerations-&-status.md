
High level list of security related items and 

## Planned for release
* Client authentication via client certificates (tlsverify)
* Thumbprint validation of vSphere systems
* Authenticated access to vic-admin (logs and status, no control)
* Automated application of RBAC constraints to provided VCH operations user



## Out of plan
### vSphere
* Automated creation of RBAC constrained user for VCH operation
* Throttling of vSphere control plane operations (DDoS potential)
* Automated installation of persistent firewall rules

### Virtual Container Host
* Certificate revocation
* VCH credentials hidden from guest
* Mutual authentication between containerVMs and VCH applianceVM on the management network

### Registries
* Custom Certificate Authority bundles for validating private registries
* Image signature validation (JWS signature on images registry)
* Registry white & black lists for secure registries

### Network
* Proxy support