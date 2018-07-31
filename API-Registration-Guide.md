# How to register an API


Table of Contents:

- [API Registration Generator application](#api-registration-generator-application)
- [Getting access to ARGG](#getting-access-to-argg)
- [Step 1: OpenAPI specification](#step-1-openapi-specification)
- [Step 2: General API information](#step-2-general-api-information)
- [Step 3: API owner information](#step-3-api-owner-information)
- [Step 4: Metadata record](#step-4-metadata-record)
- [Step 5: Access](#step-5-access)
- [Step 6: API Gateway](#step-6-api-gateway)
---

## API Registration Generator application

The API Registration Generator (ARGG) provides a means to register an API with the BC Data Catalog and to optionally opt in to DataBC's API gateway. The API Gateway provides additional capabilities on top of an existing API.

In order to use ARGG you need to have an IDIR account.

## Getting access to ARGG

Navigate to [ARGG](https://argg.apps.gov.bc.ca/int/) at the URL below or click the 'Register API' button shown when you log into the [BC Data Catalogue](https://catalogue.data.gov.bc.ca/).

[https://argg.apps.gov.bc.ca/int/](https://argg.apps.gov.bc.ca/int/)

![argg-reg-btn](https://github.com/bcgov/argg-ui/blob/master/img/argg-reg-btn.jpg)
Figure 1: Register API button in BCDC

## Step 1 OpenAPI specification

The first section of the ARGG submission form allows you to provide a URL to your OpenAPI specification to auto populate part of the form. Click 'yes' to provide a URL or click 'no' if you do not have an OpenAPI specification yet.

If yes, please provide the URL directly to the JSON file as shown below (raw in GitHub).
https://raw.githubusercontent.com/bcgov/api-specs/master/apiName/apiName.json

Although you may register an API without an OpenAPI specification, it is good practice to provide a specification file for all RESTful APIs in the **OpenAPI (3.x) format**. Specification files can be hosted in the GitHub [api-specs](https://github.com/bcgov/api-specs) repository. If IDIR authentication is required for your specification file, it can also be hosted in the [B.C. Data Catalogue](https://catalogue.data.gov.bc.ca/).


## Step 2 General API information



## Step 3 API owner information

## Step 4 Metadata record

## Step 5 Access

## Step 6 API Gateway