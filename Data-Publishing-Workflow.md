This is meant to serve as draft documentation for the data publishing workflow from the perspective of an administrator. 

# To Approve Indicator Data & Metadata Updates
For doing day to day updates from data providers, it's mostly a matter of you keeping an eye out for GitHub email notifications about new pull requests or checking the website regularly. An example of a recent email notification is one with the following subject line: `[GSA/sdg-indicators] Update 8-8-1.md (#857)` This lets you know you can check pending updates that are waiting for your review. The emails like this will link to these individual "Pull Requests" but you can always view them all at https://github.com/GSA/sdg-indicators/pulls

Be sure to click on each one and review all the changes that have been made. Ideally you would be able to test these changes on a separate copy of the website before approving, but since this step only makes them appear on the staging site, it's not the end of the world if something isn't perfect. Once you've reviewed the changes and everything looks good, you can click the big green button that says "Merge pull request" and after a few minutes you should be able to view those changes live on the staging site at http://gsa.github.io/sdg-indicators/

You should be sure to check to make sure that the changes appear on the staging site as expected and that nothing was broken in the process. If anything does not appear as expected you will want to revert that change and make the correction (or have the data provider do so) before merging in again. 

# To Publish from the Staging Site to Production Site

Here is the process to push the changes from the staging site at gsa.github.io/sdg-indicators/ to the production site at sdg.data.gov. You're going to merge the changes we've been making to the `gh-pages` branch into the `master` branch. 

From https://github.com/GSA/sdg-indicators you'll click on "New pull request" and then you'll make sure that the base on the left is **master** and the compare on the right is **gh-pages**

It should show that there is a difference of a certain number of commits and if there are no conflicts it will say "Able to merge" in green. 

Screenshot of new Pull Request button:
![screenshot of new pull request button](http://dropbox.ashlock.us/temp/skitch/Screen_Shot_2017-11-02_at_7_34_01_PM_2005885C.png)

Screenshot of Pull Request page to merge into master branch
![screenshot of Pull Request to merge into master branch](http://dropbox.ashlock.us/temp/skitch/Screen_Shot_2017-11-02_at_7_34_30_PM_20058886.png)
