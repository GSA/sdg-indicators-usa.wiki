Open SDG Tech call 14 Oct 2019

Present: Brock Fanning, Lucy Gwilliam, Savvas Stephanides, Ann Corp

Talking points
* Open SDG v1.0 – see project https://github.com/open-sdg/open-sdg/projects/5
    * Anything else that must be resolved before releasing?
    * Provisional timings for release?
    * Communication to countries using it
    * Support for countries to get them to v1.0
* Future upgrades – end goal of a button?
* SDMX export
    * Feedback from UNECE meeting re regional platform
    * World bank interest and use (on behalf of Kazakhstan)
* Translations, just general and with SDMX
* Home page layout - move bar which separates header and main content
* Read the Docs Google Analytics
* Expert review by user researcher – end Dec/early Jan
* Metadata format
    * Do we want to stay with markdown files – would csv or other format be better?
* Promoting Open SDG – suggestions for what could be built into country platforms – eg ‘Built using Open SDG’ in persistent footer.
    * CamStat example: http://camstat.nis.gov.kh/#/
    * Feature branch: http://sdgdev-813006012.eu-west-1.elb.amazonaws.com/open-sdg-link/ 
* Savvas is testing AllyMachine to test developments against accessibility standards

Notes:
Project has been created in GitHub for getting ready for V1: https://github.com/open-sdg/open-sdg/projects/5
Most issues in project are for documentation or bugs (although bugs don’t necessarily need to be fixed before version 1.
V1.0.0 will be released when it’s ready (rather than setting a date)
When V1 does come out, some countries may need physical support to upgrade (i.e. making a PR with all of the required changes)

SDG build is a dependency of Open SDG so would be good to have stable version (V1) of SDG build to be released at same time as Open SDG V1.
This would be a good time to start using object-orientated (OO) approach. Some new features are only available using OO.
Just need to alter libraries so that they use the OO code rather than non-OO code.
Countries wouldn’t need to do anything other than upgrade to 1.0.0
PR already exists: https://github.com/open-sdg/sdg-build/pull/77

Need to move translations from site repository to the Data repository – particularly important re the SDMX translations. Need then to update the guidance and starter repos.
Create open-sdg-translations repository: Would be a simple repository without continuous integrations, so that countries that can more easily fork it and customise. Would not be the global metadata. Good example of where could store the ‘Built using Open SDG’ text (Lucy’s idea). 

Use of GitHub Actions would mean could move away from use of Circle CI so would avoid SSH Keys – would make cloning site easier

Upgrade – big pain points are checking any local customisations eg if a country has overridden files then it’s a more manual developer-level process. So good to try and avoid countries having to override files – could add those as configurable options or could split out the components into smaller pieces.

SDMX translations – is it possible to process translations from the DSD? Brock: sort of – not yet fully tested. Currently it is possible to import translations from SDMX from the DSD. Next step would be for SDMX import to use keys rather than human readable codes. 

Google Analytics - analytics set up. Can use this to monitor which pages used most and where they come from.

Moving metadata to CSV? Could still edit in Prose but wouldn’t look the same. To discuss and explore in another call.

AllyMachine – produces accessibility reports - will be produced as part of the build

Agreed that Brock to go ahead with investigation of some of the issues e.g. what would need to be done, how long it may take with Savvas’ input. The once triage done, both Brock and Savvas can take development forward.

Will do review of issues list in new year to set priority order.

Feedback from user research that header items aren’t clearly visible. This could be because of the coloured bar that breaks up the header and main content. Phill (UR) mocked up how this would look. UK team to send mock-up, so this could be developed into site.

Phill (UR) carrying out expert review of UK site to look for any design issues and quick wins. Will feedback in future meeting so we can decide if we want to include any of the fixes in V1

Google Analytics shows that most users come from US and UK. A job after version 1 release could be to translate Read the Docs documentation.

Could also pick up Open SDG comms plan after v1 release.
