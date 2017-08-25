# The event at a Glance

This event is part of the [M&E Hackathons](https://wiki.autodesk.com/pages/viewpage.action?pageId=332940392) and has for goal to increase internal visibility and awareness & evangelize the Autodesk Interactive (Stingray) platform and improve on-boarding user experience for the engine and editor APIs.

## Overview of Stingray Interactive Hackathon – for M&E

Through this hackathon, participants will get exposure to Stingray’s interactive framework/engine and will learn about the complete pipeline of developing components and plugins, and making them available to users through our store.  

## Goals
Participants are asked to **create a new plugin** for Stingray (editor or engine). 

This will help:
- Increase the internal visibility and awareness & evangelize the Stingray platform
- Improve the on-boarding user experience for the Stingray API(s)

## Audience
Shotgun, Forge, Stringray, Maya and anyone else interested – this is opened to all
(note that a rerun of this hackathon will be done in January after AU, for the Live/3dsmax teams).

## Schedule
|Date|Location/Timing|Event|
|---|---|---|
|Aug 24-31|Online– wiki page|Registration period|
|Sept 1|WAR room, 14h30 and remote.|Getting started, 90 minutes’ session – mandatory for participants (and recorded)<br>Laptop optional|
|Sept 1-12|N/a|Teams’ creation and ideation phase<br>Environment setup and reading by participants (all through wiki)|
|Sept 12 9am|9am eastern, WOW room|Hackathon kickoff  |
|Sept 12-13  |All day - @ your desk – WOW room also reserved|Hackathon coding days – coding ends @ EOD on the 13th |
|Sept 14|N/a|Buffer day for video and presentation creation|
|Sept 15 |16h-17h – 10 Duke lobby|hackathon popcorn and beer showcase – live resentations from teams|
|Sept 15-Sept19|Live on the 15th, online on 18-19th |Peer voting|
|Sept 20|By email|Winners announced|

## Location 
Montreal

## Remote participation allowed?
Yes


## Recommended Team size
4 motivated hackers.

For an optimal experience:

- At least 50% of the participants in each team should have knowledge of Javascript, C++ or LUA .
- Knowledge of Flow, 3ds max, Maya or Stingray are considered assets, but are not mandatory.


## Registration
To sign up, you need to go to the follwing link <http://TODO.com> and simply add your name to the table below. 

We will be inviting participants to form their teams and find their project as of Sept 1. If you already have a team and/or a project, you can add it to the section below.

## Evaluation committee
The projects will be evaluated by our subject matter experts – your peers will also be invited to vote on their favorite project

## Evaluation Criteria
Your idea will be evaluated on the following criteria

- You must 
- Your code must work and be demo-able (working software)
- Innovation in solving a current/future customer challenge
- Overall value to Autodesk

## Bonus points will be given to teams that:
- Upload their project on the plugin store 
- Expose a limitation in the API
- Integrate with other ADSK technologies or products
- Create a very cool idea

## Prizes and awards
1500 Applause points will be given to each member of the winning team 

## Showcase
All teams will be asked to prepare and upload a 2-3min video on Atube. They will also be asked to do a live presentation to their peers on Sept 15, during our beer & popcorn showcase in the 10 Duke lobby

Remote teams will be able to present through Zoom, unless they have a local representative in Montreal.

# FAQ

#### !hat should I use to create a nice video?

TODO karine: Find link used for Forge hackothon

#### !hat if I don't have a team or an idea? Can I participate alone?
Sure!

#### Do i need working code at the end?
Yes. No Power Point hackothon allowed.

#### What if I am not an engineer, can I still participate?
If you can bribe/befriend/coerce an engineer to work with you. The goal of this hackothon is to build a new plugin so there will be a bit of coding involved.

#### Can i still participate if am working remotely?
Yes, but support will only be available through the slack channel.


#  Getting Ready

On Sept 1st Jonathan will be giving a *Getting started* session to all hackathon participants. During this session, you will learn how to setup your machine in preparation for the event, and will get links to sample applications and documentation to familiarize yourself about the API you will be using.

## How do I prepare for the event?

- Attend the getting started session on **Sept 1** – or listen to the recording of that session on [atube](todo karine).
- Setup your development environment using the *Getting Started* instructions above.
- Get familiar with the *Documentation Resources*.
- Join the slack channel
- Setup your team and plugin idea

## Plugins ideas
section for participants to better understand the different customers or internal workflows for your product.    Since many participants have a hard time finding an idea or project to work on, a small list will serve as a source of inspiration

TODO seb: Mettre des iédes de plugins

## What happens at the end of day 2?

**All teams are asked to record a video and upload it on Atube**. This video will be shown on the showcase on Friday. Once this is done,  you are done. You simply need to mark your calendar for the Friday event.

**Thursday has been left free intentionally** to provide teams with a bit more time to complete their video and presentation. Coding must stop on the 13th however.

**How do I create my presentation and video?** Use [THIS](todo karine) template as a guide to prepare your presentation and your video. Instructions are embedded in it.

## Subject Matter Experts & Getting Support

### Staying Connected
A slack channel has been created and will be opened from Sept 1st to Sept 18th. It will be our main communication channel

All participants and SMEs will be invited to join and set it up so as to receive any notifications that are posted.

### Contact info
- <jonathan.schmidt@autodesk.com>
- <sebastien.phaneuf@autodesk.com>
- <karine.roy@autodesk.com>
- TODO Carlos ou Andrew 
- TODO Robb

# [How to create a plugin?](https://github.com/AutodeskGames/stingray-plugin#step-1-install-prerequisites)

## Step 1. Install prerequisites

In order to get setup to build the Stingray getting started plugin you'll need [a Git client](https://git-scm.com/) to clone the content of this repository on your computer.

If you want your plug-in to include C/C++ libraries that extend the editor or the engine, you will also need:

-   [Ruby 2.0 or later](http://rubyinstaller.org).

-   [Visual Studio 2015 with Update 3 & Patch KB3165756](https://www.visualstudio.com/downloads/#visual-studio-professional-2015-with-update-3).

## Step 2. Get a developer build of Stingray 1.9

You can find a developer build of Stingray at the following location <http://todo jo box.com>

If you want to build your own version of Stingray you can following the instruction on the README page at this [location](https://git.autodesk.com/gameware/stingray/tree/1.9.1494.0).

# Technology Overview

Stingray is an interactive engine (and an editor) allowing a user to author games or interactive applications (VR or otherwise). The Stingray Editor supports a flexible plugin API allowing a user to enhance the capability of the editor.

## Documentation resources

- C++ sites
- JavaScript sites
- Lua cheat sheet
- Tutorials
- Stingray Lua API

## Sample Applications
Here are a few plugins example making extending Stingray. You can use these as startup ideas or as tutorials to learn how to build new plugins.

- (TODO JO) Giphy

TODO: Mettre lien GitHub de la solution fonctionnel sur 1.9

- (TODO SEB) Thunderstorm

* [Stingray Clouds](https://github.com/greje656/clouds) 

  <img src="https://github.com/greje656/clouds/blob/master/thumbnail.png" width="64">

- (TODO SEB/PC) Level editing utilities

  TODO: Test sur 1.9

- (TODO SEB) https://github.com/AutodeskGames/stingray-plugin-api-samples/tree/master/samples/flow_nodes_sample_plugin

