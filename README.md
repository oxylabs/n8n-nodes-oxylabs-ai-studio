[![Oxylabs promo code](https://github.com/oxylabs/n8n-nodes-oxylabs-ai-studio/blob/master/Github%20repositories%20banner%20v1%401x.png)](https://oxylabs.io/web-api-early-access?utm_source=github&utm_medium=referral&utm_content=n8n-nodes-oxylabs-ai-studio&utm_campaign=banner&groupid=877)

<p align="left">
  <a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=n8n-nodes-oxylabs-ai-studio&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%9A%80_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
  <a href="https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=n8n-nodes-oxylabs-ai-studio&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%9A_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
  <a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=n8n-nodes-oxylabs-ai-studio&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%8A_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
  <a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/%F0%9F%92%AC_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
  <a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/%E2%96%B6%EF%B8%8F_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>
</p>

## Disclaimer
This repository is still fully supported, but if you are using Oxylabs Web API please refer to Web API n8n nodes repository:
[Web API n8n nodes](https://github.com/oxylabs/n8n-nodes-oxylabs-web-api)

# n8n-nodes-oxylabs-ai-studio

This is an n8n community node. It lets you use Oxylabs Ai Studio Apps in your n8n workflows.


[n8n](https://n8n.io/) is a [fair-code licensed](https://docs.n8n.io/reference/license/) workflow automation platform.

[Installation](#installation)  
[Operations](#operations)  
[Credentials](#credentials)  <!-- delete if no auth needed -->  
[Compatibility](#compatibility)  
[Usage](#usage)  <!-- delete if not using this section -->  
[Resources](#resources)  
[Version history](#version-history)  <!-- delete if not using this section -->  

## Installation

Follow the [installation guide](https://docs.n8n.io/integrations/community-nodes/installation/) in the n8n community nodes documentation.

## Credentials

Sign up and get API KEY from [here](https://aistudio.oxylabs.io/settings/api-key?utm_source=github&utm_medium=referral&utm_content=n8n-nodes-oxylabs-ai-studio&groupid=877)

## Compatibility

node was tested against version `1.100.1`.

## Resources

The node includes four resources: Scraper, Crawler, Browser Agent, and Search. These correspond directly to the same applications available in Oxylabs AI Studio’s [web apps](https://aistudio.oxylabs.io/apps?utm_source=github&utm_medium=referral&utm_content=n8n-nodes-oxylabs-ai-studio&groupid=877).

The parameters are nearly identical to those offered by the official SDKs ([Javscript](https://www.npmjs.com/package/oxylabs-ai-studio) and [Python](https://pypi.org/project/oxylabs-ai-studio/)).

An additional parameter not found in the web interface is `render_javascript`, which is especially useful for handling websites that rely on JavaScript for rendering content.


## Usage

- Scraper is useful for extracting information from a specific URL without getting blocked.

- Crawler is ideal for scanning an entire domain to collect URLs and their content in order to locate specific information.

- Search helps retrieve the latest information related to a particular query.

- Browser Agent controls a remote browser and can perform interactions, such as logging into an app and clicking buttons, making it valuable for scenarios that require user-like actions.



## Version history

- 0.1.0: First version released


