## Project Description
This project aims to provide a mobile-friendly online photo sharing application. It encourages photographers to share their work by providing an easy to use application and connecting them with others. This application also provides a platform for photo lovers to find and enjoy wonderful photograph. Photographers can post their photos from their pc and mobile devices. A post can include multiple photos, description, time and location. Photographers can manage their post by editing or deleting photos and the information. Photographers can categorize their photos, such as people, nature, city and animal. Then users can browse photos in a particular category. Registered users can comment, like and bookmark photos. They can also follow photographers to get update of their works. And they can create public or private albums for the photos they like. Each album has a name and an optional description. Public albums can be viewed and saved by other users. Anonymous users can view photos, but don’t have those functionalities of a registered user. Photographers have all the functionalities of a regular user. And they can reply to the comments of their posts. They can delete inappropriate comments. Users can set up their profile and create an account, or login using their google or Facebook accounts. Users could search for photos, which are retrieved from another web service. Users can view the details of the results. Photos in the search results could be bookmarked and added to albums. Photographer and viewers can customize their page by setting a background image, and choose what information to be displayed to others. A photographer’s page shows a list of his posts. A viewer’s page shows his public albums.

## Problem Statement
Many people like taking photos. Photographers may want to share their works online, get inspiration from other photograph and connect with other people. Many photo enthusiasts enjoy watching good photos though they don’t share their own photos. They want to easily find wonderful photos, follow their favorite photographers and interact with others.

## Proposed Solution
The needs of easily sharing and viewing photos can be met by an online photo sharing application. This web application allows photographers to upload and manage their work on pc and mobile devices. Viewers can browse those photos on a device that can connect to internet. This web application is built on MEAN stack and made to be mobile-friendly. A web service is used to retrieve photos from another website.

## Potential Domain Objects
Photo: A photo object has the url of the image, owner, number of likes, comments received, and other metadata.

Post: A post object has at least one photo, owner, time, and optional description, location.

Album: An album object has a name and optional description. It is a collection of photos created by users. Those photos can from different photographers.

Category: The category is an enumeration data type. This refers to the category of a photo. Sometimes a user wants to browse photos in a specific category.

## Potential Human Users
Photographers: They take and post photos.

Viewers: They view, enjoy and save photos. But they don’t post photos.

Sellers: They can advertise and sell photographic equipment, such as cameras, lens and tripod.

## Goals the User Could Accomplish
Photographer
* Upload and share their photos online.
* Receive comments from other users.
* Follow other photographers to get inspiration.

Viewer
* View and enjoy photos.
* Follow their favorite photographers and get update.
* Comment and like photos.
* Create and share albums.

Seller
* Sponsor the website
* Post photos to advertise their equipment.
* Interact with users to increase their reputation.
* Find photographers to cooperate with them.

## User's Relations With Other Users
Photographer
* Receive comments and likes from other users.
* Follow other photographers.

Viewer
* Follow photographers
* Save albums created by other users.

Seller
* Advertise to certain users
* Sell equipment to photographers

## User's Relations With Domain Objects
Photographer
* Upload photos
* Create posts.
* Categorize photos
* Manage posts

Viewer
* View photos
* Comment and like on photos
* Create albums
* Add photos to albums

Seller
* View photos
* Upload photos
* Create posts

## Relations With Other Domain Objects
* A post can include many photos.
* An album can contain many photos.
* There could be many photos under a category.
* A photo could have multiple categories.
