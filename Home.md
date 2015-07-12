Welcome to the digital-administratione-iura wiki!
**Digital Rights Management Architecture**


News Agency  needs a platform for managing the major parts of its business The media needs to be protected using windows Media DRM technologies. The agency wants the platform to support its new collection and distribution operations and wants the latest DRM technologies to be applied to protect the media in distribution.  

The following functional features need to be supported:

News Collection and publication related back-end operations
News Portal to distribute news first hand to the public
Managing internal users**** and groups easily using an LDAP directory
Generating analytics data for the news portal
Support uploading of news to the agency’s youtube channel

## Functional Architecture

The key functional modules are NewsMedia Management, User Management, Analytics, Portal and Integration with Youtube.

### News Media Management



Asset Creation & Capture, Asset Management, Asset Usage are the sub modules of the News Media Management.

Asset Creation and Capture

Creation of content needs to be managed. This includes asserting rights when content is first created by various content creators/providers.

Asset Creation and Capture consists of Rights Validation, Rights Creation and Rights WorkFlow

Rights consists of permissions, constraints, obligations and Right holders. Usage permissions consist of Play, Print and Reuse permissions. Obligations are pay,tracking and loyalty points. Constraints are Count, Time and Territory.

When content is created, ASF  (Advanced Systems Format) is used for DRM rights. Info Header consists of size, width, height, planes, compression, imagesize, clrused, clr important, srcRect, TargetRect BitRate, BitErrorRate, AvgTimePerFrame and pixel formats (32bppRgb 24bppRGB,16bppRGB555) .

Media type header has major type, fixed sizesamples, temporal compression, sampleSize, Format type, unkptr and format size.

Content state can vary from started, closed, stopped,Error, EOF, Missing Codec, BufferingStart, BufferingStop, Locating and Opened.

While the content is played the License and DRM statuses are checked. DRM statuses are as below:

No Rights
No RightsEx
Needs Individualization
LicenseURLSignatureState
AcquireLicense
Indvidualize

License is read from the DRM header. License has states which are No Right, UnLimited, Count based, From date, Until Date, FromUntil, CountFrom, CountUntil, CountFromUntil and ExpirationAfterFristUse.

While the asset is copied, errors are triggered for VIDEO_CODEC_NOT INSTALLED, AUDIO_CODEC_NOT_INSTALLED, INVALID_OUTPUT_FORMAT, VIDEO_CODEC_ERROR and AUDIO_CODEC_ERROR

Content is stored in the fieserver. Content Location URL and metadata are stored in a relational database.

**Asset Management**

To manage and enable the content is asset management. It includes accepting content from creators into an asset management system. The systems need to manage the descriptive metadata and rights meta data.

Asset Management consists of Repository and Sharing. Repository has metadata management, content management. Metadata consists of Parties, Rights and Works.

Sharing package consists of payments for licenses and fulfilment for packaging.

Media are of different types: WMAudioV9, WMAudio_Lossless, WMAudioV7, WMSP1, WMAudioV2, ACELPnet, WMV1, MSS1, MSS2, WMV2, WMV3, MP43 and MP4S.

**Asset Usage**
Asset usage supports constraints over the content in the system.  Permissions management and Tracking management are the packages in Asset Usage Module.






### User Management
This module supports features of creation, updating, getting and deleting users and groups. The users are stored in LDAP/Active Directory and groups are managed in LDAP.
### Analytics
Analytics will be web based and Microsoft BI SDK will be used for reporting and Business intelligence.
### Portal
The News Portal will be web based. The content will be retrieved from the database and file server. The location URL will be in the database. The file server will have the content.
### Integration - Upload to Youtube
Content is uploaded to Youtube. Before uploading, content is stored in the fileserver and the location URL is stored in the database.

## Technical Architecture

Back end operations of news agency will be performed by .net Windows app. News portal will be ASP.net based web application. Users and groups management is performed using Windows
.Net application. Analytics will be .Net web application using Microsoft BI SDK.  Uploading to youtube channel is done through a web application accessed by the browser. DRM (Digital Rights Management ) will be done by Windows Media DRM Technology.

Opensource windows media .net library is used to create managed applications with interfaces of Windows Media SDK. The reference library is available at : 
http://windowsmedianet.sourceforge.net/
### Windows Media DRM Technology

Windows Media DRM SDK can be used to protect content and to play protected content. DRM is not supported by x64 version of the SDK. Windows DRM SDK versions are version 1, 2, 7, 9 and 10. Older content and players might have different versions of DRM headers and licensing information. The new system need to protect the content  by using objects of SDK for various versions  1 and others.

**ASF (Advanced Systems Format)**

ASF is format for windows media audio and video content.WMA or WMV is used to specify an ASF file that has windows media audio and video codecs.

ASF format goals are:

efficient playback from media servers, HTTP servers and local storage devices
scalable media types support for audio and video
single multimedia composition permitted for different bandwidths
allowing authoring control over media stream relationships
independent of any particular multimedia composition system

ASF file Header object contains general information about the file - metadata,file size, number of streams, error correction methods and codecs.

Data Object contains the stream data organized in packets. Simple Index object contains a key frame pairs that enable applications to seek through a file efficiently.

**Profiles**

A profile is a collection of data that describes the configuration  of an ASF file.  A profile supports mutual exclusion, stream prioritisation, Bandwidth sharing and Data unit extensions.

The encoding application uses the IWMProfile Manager::LoadProfileByData Method to load the saved profile. Profile editor is used to create profiles.

Profile data is stored on disk in form of an XML file with the .prx file name extension. System files are stored in a file named WMSysPr9.prx.


**Content Types**

Inputs of type RGB and YUV formats are supported. Audio codecs support  PCM. Compressed audio and video can be passed in an input stream. Output is typically in the form of uncompressed audio or video data.

**Protecting Content**

Protecting content consists of encrypting the data section of the file and the file header that enables the content players to decrypt the content. Encryption of the content is done through digita keys using encryption algorithms. A key is made up of private key and public key.

When a file is protected, it cannot be decrypted without a license. A license has information related to terms of use for protected content.  Users can acquire a license through a web page to access the content.

**Reading Protected Content**

License is required to read protected content.DRM components check internally license restrictions. Application enforces some of the license restrictions. Windows Media Format SDK has objects to assist the user in acquiring licenses for content. Administrative tasks will be there for updating DRM components and backing up licenses.

**Live DRM**

Windows Media 9 series can DRM protect files or stream. This is for protecting live broadcasts such as pay er view or sporting events.



**Backing up and Restoring Licenses**

A fraud detection policy restricts the number of time the licenses can be restored from the back up.

A License Management service is used to restore the license.


**MetaData Editor**

The metadata editor has capabilities to edit applications to examine the DRM  header in a protected ASF file and attributes in the content license.


**Output Protection Levels**

Windows Media DRM 10 has features to create licenses with flexibility. Output Protection levels can be specified for playback and copying.  Previous versions had separate actions for various kinds of devices supported for copying - SDMI, non-SDMI and Red Book Audio CD.

**License Revocation**

Windows Media Format SDK has methods to revoke a license after interacting with issuer’s website. The process of revocation involves messages being passed back and forth between the client and web based application created by the license issuer.

**Windows Media DRM for Networked Devices**

Windows Media DRM 10 for network devices can be used to stream protected content to digital media receivers on a network.  This is a protocol  for securely communicating with network devices. Maintaining a database of network devices, validating the network proximity of those devices and converting DRM-protected content to a secured transport format are the features supported by this component.

**PlayList Burning**

Windows Media DRM 10 licenses support copying playlists of protected files to RedBook Audio CD
License can limit the number of times content being copied to CD in a play list and number of times a specific play list can be copied. SDK has ability to check all of the files in a play list if they are licensed for playlist burning.



