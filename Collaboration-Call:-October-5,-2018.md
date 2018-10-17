## **1. Technical Updates**

**Pre-call technical catch-up** - see below

**UK team**

* Brock, Chris, and Ann have been having technical calls before these calls. And Ann has been found it very valuable so far. They will invite Phil to the calls and will share some of the notes.
    * They discussed the mapping platforms
        * User end is almost ready but it isn’t integrated as well with the platform.
        * Chris is going to be working on it but will probably bring a developer in to work on it. Brock will help test it.
    * Jekyll themes
        * Working on testing  and incorporating  these changes into the platform. 
    * Global platform
        * People working at ONS in newport and are working on doing a session on WDF on the global platform. 
        * Over time they will be exploring this option
        * Global platform is a platform for all SDGs and is kicked off by the UN big  global working group. Would be a place to share methodology and data from all different platforms. https://www.officialstatistics.org

**US team**

* Kali reviewed the differences between the charts and noticed that there were still some discrepancies between the graphs.
    * Brock fixed the yes/no graphs so but there is a pull request for them and they should be fixed soon. 
    * Kali will do another review once the pull request is done
* Phil did a trial run for the process for the final push. Will follow up with Kali about the new changes before the push is made.
* Angela made an issue about the new logo to see if the logo placement and size works.
    * Kali thinks we should leverage the UK or other existing logos. And a high-contrast version should be used, whatever logo is selected. We could also append whatever flag is needed on the logo
    * Brock, may not find a high contrast version of some of the icons, like for the different languages. 
    * Ann - would it be better to go for  a logo without any text to make the translation process easier? 
    * Kali - Could we do a mockup of this? 
    * Angela needs an image of the small flag. Phil will send this to her. 
    * Further discussion on the logos will be done through email and Github today.
    * More icons and graphic resources can be found here: https://www.globalgoals.org/resources
* Kali - can we have a box on the website that would have announcements and would reflect what is new on the site for the 2020 review.
    * Phil and Brock have been thinking about this and have setup a spreadsheet that has updates.
* Kali - data call is running late. Thinking of using the old site for this data call. Would just need to re import the data for the new merged site. Technically, the new site works but they want consensus before making it live. 
    * Phil - Before the site goes live, there should also be a better system for maintaining continuity. OR we could make a clean break. Kali would prefer being more conservative and keep the continuity. Brock, it is possible to maintain some of the history in another repository.
    * Kali- should address this in a few weeks. 
* Phil is working on having everything ready for the site today. Brock says there are a few issues still but could still go ahead with the new site because they are minor. 
    * Kali will review the site and all the different indicators before it goes live.

**CODE team**

* Brock has been working on translation functionality. It is now possible to export the languages into a spreadsheet with two columns. The only thing that is needed is to work through the spreadsheet and then would need to import it back into the website. 
* Brock did a proof of concept of the Baltimore subnational platform at the SDSN Trends data day.
    * Will report back about the major takeaways from the event. 
* Finished a tutorial on deploying to Amazon S3 and is working on the section on TravisCI before finishing. 
* Working on an automated import of UN metadata and translations.

**Country/subnational interest in cloning the NRP**

* Katarina - CODE was at IODC. There were two sessions on SDG reporting. Talked about bringing open data and official statistics together. 
    * Jamaica has forked the US platform. Their statistician, Marsha Windross, demoed the site for her. Katarina will follow up with her to help Jamaica collaborate with us going forward. 
        * Kali’s concern is that as more countries fork we need to make a list of them so that they don’t get left behind when we merge the platform. There is a process for this that will be done with Rwanda.
        * There were also be some issues with CI that need to be sorted through. 
* Jeanne Holm is very interested in forking the site for LA. 
    * Brock made contact with her at the SDSN meeting and advised her to wait to fork it until there is a stable version. 
    * Phil used to work with her data.gov. She would be a great person to  have on board this project. 

## **2. Upcoming events/conferences**

## **3. Next steps**

* Touch base about icons and logos
* Phil will work on the yes/no binary issue on the data repository and will let Kali know when it is OK to start testing
* Focusing on making the switch to the new site or confirming that we are ready to move to the new site soon. 
* Kali is supposed to be on annual leave next week but will be available by email.

---

## Pre-call technical catch-up

**1. Mapping**
* Brock will start a Github issue to discuss the desired features for mapping
    * Chris will respond with list of features that prompted the MapTemplates approach
* Things to consider include:
    * Performance on mobile phones
    * Which is better:
        * adding features to Doug/Shane solution?
        * integrating MapTemplates approach with CSV data?
        * something else?
    * Brock will look at recent commits on Github repo for MapTemplates and offer any help
    * Chris fixed an issue with black outlines when data was missing
    * Chris identified the spot in the code where a problem with the years display might be fixed
    * Ghana's fork doesn't include embedded map functionality, and the Doug/Shane solution may not be sufficient for their needs. If worse comes to worse, Brock can submit a PR for Ghana to add the embedded map functionality

**2. Global Platform**
* There will be an unveiling/launch event at the World Data Forum
    * Ann will try to get more details and info on invitations
* It was suggested to host the UK's NRP on the Global Platform
    * Brock curious if "host" means serve the website files, or maintain the data there
* Mark Craddock may contact Brock

**3. Testing the shared platform**
* Chris has provided Brock with sandpit for testing out the shared platform
* Brock will submit a PR to get started testing
* Ann asked if the shared platform will yield any performance benefits
    * Brock says there will be no fundamental difference in performance
    * Local development will be slightly different but still easy
* Updating existing forks like Rwanda and Ghana will involve a pull-request that Brock can create, which will mostly be deleting files

**4. Icons**
* Brock asked if there was any Photoshop macro (or similar) for creating high-contrast icons
    * Ann is not aware, as all of the icons were created by Doug and Shane