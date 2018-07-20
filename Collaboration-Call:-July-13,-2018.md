## **1. Technical Updates**

**UK team**

1. On our staging site, we have an example of embedding a map into the tool – see 3.a.1 https://onsdigital.github.io/sdg-indicators/3-a-1/ . This is currently controlled by adding the link to raw metadata (it’s not a field in prose at the moment). This approach could be used for embedding maps developed in various software.
1. We are exploring options for providing maps, including a MapBuilder tool developed within the ONS Digital Publishing team.
1. We are currently undergoing an internal review of how well we meet the [UK Government Digital Service Standards](https://www.gov.uk/service-manual/service-standard) which includes a technical review. We will share any relevant recommendations.
1. We have been developing a way of automating the bulk loading of metadata using Python scripts – happy to share such resources. Alongside of this work, we’re also reviewing where/how store some of the metadata information.
1. Martin our developer has resigned so we have restarted recruitment and are exploring how resource development in the short-term.

**US team**

1. Phil: scheduling some time next week to get caught up on email and tasks.
1. One thing that may come up in the near future is that GSA has an audit of the third party integration that they are doing with GItHub. Could potentially be more scrutiny about the Github/OAuth prose.io authentication. May need to look for an alternative.
1. Update from Angela on the French translations: last heard was that they were going to look into a PHP refresh or reload. When one clicks on the icon from Spanish or French, then it kicks you back out to the English version. Phil is going to take a look at this.
    1. Is the end result to translate the URLs for pages? Yes, for each language there should be a unique URL that is generated from a script and the translation spreadsheet. This is something that we should look into for future developments. Phil: in terms of best practices, it should be in the target language, but there is a question about how much work we want to put into it.

**CODE team**

1. Brock: working on a quick training between wide and tiny data formats. Would like to talk to data providers. Does the US or UK know of any data providers or power users?
    1. Ann: they don’t have people outside of the department supplying data, at the moment, but they could have a chat with someone on the team. On  the US side, Kali may be able to tell about someone.
    1. Phil went through this process with the department of education, possibly Tom. Kali will be going there for a seminar with Jen Park and can check in.
1. Brock working on multilingual functionality on the UK platform. He has a proof of concept ready for feedback [here](http://brock.tips/sdg-indicators-1/). The question he had was about whether or not the URLs will be translated. Could have some effects on the implementation and the language switcher. Right now, all of the URLs are the same except for a short prefix (“es”, “fr”, etc).
1. Working on a bug that he found with internet explorer. Has a Javascript polyfill that he thinks has fixed it.
1. Needs to migrate the US metadata keys to match what the UK platform expects. This could be an opportunity to revisit the keys and standardize them. UK has been trying to streamline them, like trying to identify which data are proxy indicators.

**Country/subnational interest in cloning the NRP**

UK updates:
1. ONS SDGs team visiting Rwanda in August for skills transfer on data loading and managing the SDGs reporting platform.
1. Our head of International Development has learned that Australia have taken a copy of the US/UK platform and we think they aim to launch later in the summer alongside their VNR.

## **2. Upcoming events/conferences**

1. CODE is going to be presenting at WDF with UNSD and UNICEF. The presentation will feature ignite format presentations on country experiences with SDG reporting and how people are following the principles and guidelines for reporting. Will anyone else be attending:
    * US: There will only be two attendees from US from Census bureau but not Kali or anyone else from the US team.
    * UK: Normally someone from the UK goes but they are usually an employee that is higher up.
1. Side event for the HLPF today. Kali: Main event is actually next week when the minister will do a presentation next week on the final document.

## **3. Next steps**

1. Phil is going to follow up on the French translation issues with the site and PHP refresh.
1. Kali is going to check in with data producers from the department of education to find a contact for Brock to speak with.
