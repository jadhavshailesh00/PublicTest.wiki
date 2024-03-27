# Deployment Guide for ProdServerCICD

## Overview

This guide explains the deployment process for ProdServerCICD using the Prodpipeline.

### Trigger

Deployment is automatically triggered on push events, specifically tags matching the pattern v[Major].[Micro].[Minor].

### Deployment Process

The deployment process involves configuring the Prodpipeline, which is triggered on pushes to the main branch. It listens for tags matching the versioning scheme (e.g., v8.0.1) on the main branch to initiate deployment.

### Versioning

**Versioning Scheme:** Semantic Versioning (vΧ.Υ.Ζ)

- **Major Version (X):** Introduces new features or enhancements without breaking changes.
- **Micro Version (Z):** Indicates significant changes or breaking changes that may affect existing functionality.
- **Minor Version (Y):** Represents bug fixes or patches without altering functionality.

### Choosing the Release Tag

When creating a release, choose the appropriate tag following the semantic versioning scheme:

- **Major Version:** Increment the major version for significant updates or the introduction of new features.
- **Micro Version:** Increase the micro version for bug fixes or patches that do not alter functionality.
- **Minor Version:** Increment the minor version for significant changes or breaking changes that require adjustments.

## Conclusion

This guide provides a comprehensive overview of the deployment process for ProdServerCICD using the Prodpipeline. By following the outlined steps and adhering to the semantic versioning scheme, you can ensure smooth and efficient deployments to production environments.
