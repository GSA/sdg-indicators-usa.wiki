## **1. Technical Updates**

**UK team**

* UK’s new in-house developer Savvas Stephanides started 4 March and has been testing the Quick Start guidance.
* UK contractor Doug will be available on an ad hoc basis over the next month or so for handover.
* Brock has been working with Savvas to learn how to clone the site. 
* Maps - Chris has been testing latest version and liaising with Brock over some fixes. Test maps exist for Rwanda, and two UK maps have now been published.
* Build time – Doug has worked to speed up the build repo time (scope to extend this to other users).
* Feedback from New York/DfID that SDMX feature is a key priority. Will discuss further at next Tech call scheduled Mon 11 March. Currently starting to align our data with the DSD.

**US team**

* Statistical Commission and side events this week. Phil and the US team was working on getting support to confirm the translations. Also working to provide an overview and get the word out about the project. Had a meeting with the UNSD contacts, though many people didn’t make the meeting, Abdula was able to make it. 
    * Abdula initially said that the translations may not be something that they can help with because of costs and coordination concerns but warmed up to the idea by the end of the meeting. 
        * From an SDMX perspective, he wanted to do the translations for the data structure definitions. But there was a need to try and figure out how it would be updated and translations are not typically something they assist with.
            * Ann - one other issue is updating the translations as the changes to the SDGs go into effect. How do we flag some of these changes as they happen?
                * English and French are available in machine readable formats
        * He wanted the URLs for the different spreadsheets. And he wanted to review the structure of the files. 
        * There may be an opportunity to engage with countries to support the translation moving forward
    * At the end of the meeting it did seem like they may be more interested in supporting this.
        * From the side events  at the meeting, there was a lot of interest in the project. Splitting the project into different repositories seemed beneficial. 
        * One of the updates to the principles is using modular formats and this translations piece is a great example of that. 
    * Three different parts of the site for translation:
        * DSD, reference metadata, and the rest of the content. 
            * Reference metadata are the human readable parts of the DSD.
    * Some energy towards using data packages and CSV files to align with SDMX
    * Justus from Germany has been helping to check the translations. Armenia could be another helpful partner to work on this. 
* Was helpful to have a common name for the project at the UNSC conference. Ann said the same thing about it being helpful.

**CODE team**

* Brock has been cleaning up the repository by using Ruby Gems. 
    * Cleaning up old files and cleaning up the code. This is mostly around multilingual work. 
* Will be releasing Open SDG version of 0.4.0 later this weekend. This will hopefully resolve some of the problems that Armenia has had.
* Brock has been doing research on what countries do for disaster recovery. Other projects use other cloud services to backup. Another way to do this would be to rely on all of the developers clones
    * From the UK perspective, they need to back up their work. They probably need a local if not a central copy. 
* Brock would like to move forward with the videos on how to fork the platform, and how to edit data/metadata. GSA may have some expertise doing this work. Brock could record the screen cast, then the folks from GSA could rerecord. 
    * Phil said it would be easy to get support from the office on the task. 
    * Chris said his office could help create the GIFs.
* Comms plan
    * CODE revised the timeline and sent around the new document.
    * Would appreciate comments on the case study template
        * Ann requests a shorter, more simplified version. Ann has started writing something for Rwanda. We could go ahead and deal with this on our own first. 
    * What is the process for handling requests for support? Would appreciate input on how this will work in practice
        * Could either have contact people for different aspects
        * Or a general email that would go to multiple parties and then would be discussed at the calls

**Country/subnational interest in cloning the NRP**

* Feedback from UK Statcom attendees reiterated Kyrgystan interest in using Open SDG. Can discuss further with UNSD in next meeting about DfID-UNSD project.
* UNICEF who support the OECD.Stat suite have expressed interest in discussing with our group possibilities for linking our work.
* Rwanda – Creating two Open SDG maps to display Province and District data
* Ghana – ONS aiming to transfer Ghana platform to Open SDG this month and Chris will lead a remote training session on managing the new platform. Ghana very interested in re-using the analytics dashboards Lucy has set up.
* Kenya – ONS have strategic partnership with Kenya National Bureau of Statistics (KNBS) and we are liaising with ONS strategic adviser there to set up a demo and discussion on Open SDG.
* Germany is continuing to work on their fork
* Armenia is making the push to wrap up any remaining issues 
* Kazakhstan project is moving forward. CODE is waiting  on the contract going through. 
* CODE will have a meeting with Jamaica. CODE working with Leesha and Jamaica has been working with a business school so there have been some challenges working with all the different actors but it is moving forward now

## **2. Upcoming events/conferences**

* Ann/Kali at UNECE experts meeting 15/16 April in Geneva. Could have opportunity for face-to-face meeting with Kyrgystan representative who is attending.

## **3. Next steps**

* Investigate the SDMX API with the Cambodia example
* Follow up with GeoJSON specs for creating GEOJSON file 
