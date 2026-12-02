---
layout: default
img: estimating_time.png
caption: Don't Panic
img_link: https://xkcd.com/1658/
title: Final Presentation
type: Project Milestone
number: 4
active_tab: homework
release_date: 2026-12-01
due_date: 2026-12-17 23:59:00EST
poster_date: 2026-12-14 12:00:00EST
room: TBD
submission_link: https://blackboard.umbc.edu/ultra/courses/_112447_1/assessment/test/_8946681_1
materials:
  -
    name: Poster Template
    url: poster-template.pptx
---


<!-- Check whether the assignment is ready to release -->
{% capture today %}{{'now' | date: '%s'}}{% endcapture %}
{% capture release_date %}{{page.release_date | date: '%s'}}{% endcapture %}
{% if release_date > today %} 
<div class="alert alert-danger">
Warning: this assignment is out of date.  It may still need to be updated for this year's class.  Check with your instructor before you start working on this assignment.
</div>
{% endif %}
<!-- End of check whether the assignment is up to date -->



<div class="alert alert-info">
This assignment is due on {{ page.due_date | date: "%A, %B %-d, %Y" }} before {{ page.due_date | date: "%I:%M%p" }}. <br>
The presentation day will be on {{ page.due_date | date: "%A, %B %-d, %Y" }} from 10:30am - 12:30pm in {{ page.room }}.<br>
Posters must be submitted for printing by {{ page.poster_date | date: "%A, %B %-d, %Y" }} at {{ page.poster_date | date: "%I:%M%p" }} or earlier to <a href="mailto:gweiss@csee.umbc.edu,skyejonke@umbc.edu">Geoff Weiss and Skye Jonke</a>.
</div>

{% if page.materials %}
<div class="alert alert-info">
You can download the materials for this assignment here:
<ul>
{% for item in page.materials %}
<li><a href="{{item.url}}">{{ item.name }}</a></li>
{% endfor %}
</ul>
</div>
{% endif %}


{{page.type}} {{page.number}}: {{page.title}}
=============================================================

Here are the requirements for the final submission of your project. Please refer to the appropriate section below for your project type.

## How will the presentation day work?

### Making the Poster
* Posters should be size **22 x 34**. This can be 22" tall and 34" wide or vice versa.
* I have provided a Powerpoint [poster template]({{page.materials[0].url}}) for you to use. You're welcome to adapt it as much as you like except make sure to keep it 22 x 34 (or 34 x 22). It's currently set to 22 x 34.
    * You are not required to use the template at all, but make sure it's the correct size. You can also make a poster in LaTeX, if you prefer.
    * You are not allowed to make a poster using AI.
	* If you want Dr. Martin to look at your poster before you print it, be sure to give them a couple days before you want to print it.
* Please email your poster to [Geoff Weiss and Skye Jonke](mailto:gweiss@csee.umbc.edu,skyejonke@umbc.edu) by **{{ page.poster_date | date: "%B %-d" }}** at {{ page.poster_date | date: "%I:%M%p" }}.
	* Save your poster as a **pdf** before sending it to Geoff & Skye.
	* When your poster is ready, it will be in ITE 325 by the front desk and will most likely need to be trimmed. **Please pick up your poster and trim it** before coming to the presentation day on {{ page.due_date | date: "%B %-d" }}. Please let Lara know if you can't pick the poster up during business hours (9am-5pm) so she can get it for you.	
* In addition to emailing the poster to print, please submit the pdf on Blackboard. The poster pdf can be submitted by {{ page.due_date | date: "%B %-d" }}.

	

Here are some example posters from previous classes for your reference:
* [Example Poster 1](team1-poster.pdf)
* [Example Poster 2](team3-poster.pdf)
* [Example Poster 3](team6-poster.pdf)


### On Presentation Day
* Posters will be either attached to the walls or presented on easels around the room ({{ page.room }}).
* Please be in {{ page.room }} on time or a bit earlier to help hang your poster!! (10:30am on {{ page.due_date | date: "%B %-d" }})
* The presentations will be open to the university, broadly, but mostly focused on CSEE folks.
* Within your team, designate some members to be "group 1" and the rest to be in "group 2". The first half of the time group 1 will present and group 2 will walk around and look at other posters/demos. Everyone will switch halfway through so that you all get a chance to see each other's work. You don't have to tell us who is in which group; this is just to let you know what's going to happen on presentation day.
* There will be a voting box where visitors can vote for their favorite presentation(s). The team with the most votes will get 2 points of extra credit on Milestone 4.
* **For demo teams**: Please bring a laptop and charger, and have your demo ready to be played with.

<div class="alert alert-info">
If you do not attend presentation day, you will get 10 points off of your grade for this Milestone.
If you have an appropriate excuse for not attending, please let me know and this may not apply, depending on your situation.
</div>

### Poster Grading
The posters will be graded on three main criteria:
* __Content__: (5 points) The poster contains enough relevant information that someone can get the highlights of the project without you necessarily presenting (although you will still be presenting it).
	* Information is written in clear language.
	* Contains: 1) an introduction to what you did, 2) information about the methods/system, and 3) any results/discussion (for paper teams) or takeaways (for demo teams).
* __Visuals__: (5 points) The poster contains relevant visuals without overwhelming the reader, and the text organization is nicely displayed and not too "wordy".
* __Presentation__: (5 points) Presentation is professional & clear, and demo is mostly functional (if you have a demo).





---

## Demo: Build a novel interactive experience

The final deliverable is the demo itself and a poster. Your demo should be a complete program that can run end-to-end.

Your demo should:
* Be able to be run by following the read-me.
* Be posted on GitHub (or the repository site of your choice). You are welcome to make this private or public. If you make it private, please add Lara and the person grading your project as contributors. Lara's GitHub username is lara-martin.
* **Not** be edited after the deadline. We will be grading the last commit pushed before the deadline.

In a separate document called `group#-supplement.pdf`, provide the
__LLM Use Statement__: Describe exactly how you used LLMs to generate **parts of your code or content for your read me**. <a href="{{ site.baseurl }}/index.html#using-llms-or-generative-ai" aria-label="LLM course policy">Refer to the syllabus for guidance.</a> If you did not use **any** generated content, please state so. Again, you are not allowed to generate any part of your poster.



### What to Submit
Submit the following to [Blackboard]({{page.submission_link}}):
* The link to your repository.
* `group#-poster.pdf` which is your poster.
* `group#-LLM.pdf`, the LLM use statement.



### Grading
<div class="alert alert-warning" markdown="1">
You will get full points if you 1) include all of the material listed above and 2) incorporate the feedback you got from the previous submission.<br>


* Poster Content - 5 points ([See description above.](#poster-grading))
* Poster Visuals - 5 points
* Poster Presentation - 5 points
* System Diagram  - 5 points - Updated to reflect your final system. This can also be put onto your poster, if you want.
* Minimal bugs - 5 points - Runs from beginning to end with minimal bugs (1-3 bugs, depending on the size/type of bug).
* Complete - 5 points - The demo does what the previous milestones' architecture claim to do (within reason).
* Read Me - 5 points - A document explaining what your system is, what it's supposed to do, and how to setup and run your demo. **All of the written documentation from the previous milestones should be in this read me.** Put the readme in the `README.md` file of your repository.
* LLM Use Statement - 1 point


Total: 36 points
</div>
---

## Paper: Attempt to answer a research question about neurosymbolic text generation

The final deliverable is the paper itself and a poster. The paper will be a continuation of the same one you've been building on.

<!--
Here are some example reports from previous classes again to aid you:
* [Example Report 1](example_report-2022-1.pdf)
* [Example Report 2](example_report-2022-2.pdf)
* [Example Report 3](example_report.pdf)
-->



Your paper needs to be in a conference template, written in LaTeX.
* You can use [Overleaf](https://www.overleaf.com) to write LaTeX papers together. The CSEE department has a subscription to Overleaf now, so you should be able to have multiple collaborators on the same paper.
* If you do not have a conference/workshop in mind, I recommend that you use the [template from the Association for Computational Linguistics](https://www.overleaf.com/latex/templates/association-for-computational-linguistics-acl-conference/jvxskxpnznfj).




Your paper should include the following sections:
<div class="alert alert-warning" markdown="1">
Note that at this stage the questions below are *guiding* questions. Do not include the questions themselves in your paper and make sure that what you write in each section builds to be one cohesive section. Your content in each section should contain information beyond these questions as well.
</div>

<div class="alert alert-warning" markdown="1">
<b>Science 101</b><br>
A *research question* should be **something that can be proved true or false.** An example of a *bad* research question might be "Which dog is the best dog?" because it cannot be rejected (i.e., null hypothesis). <br> A *better* way to rephrase this---by potentially looking at the same problem---would be to ask "Is Pharaoh a good dog?". This can then be tested. You just need to define how to measure "goodness" in this case.
</div>

Your paper should have the following components, in order:

1. __Title__: What are you calling your study?
2. __Abstract__: A high-level overview of the paper and what people should take away from it if they aren't reading the whole thing.
3. __Introduction__: What research question(s) or problem are you trying to solve? (Start numbering sections from here.)
  - Why this it worth researching?
  - What contributions does this work make? (i.e., What are you doing that's novel?) You might have to compare to other research.
4. __Related Work__: What previous research has been done on this research question?
  - I want you to do a deeper dive of the related work now. Find **at least five more papers** (for a total of 8-10+) to add to the narrative you've written so far.
5. __Methods__: What are you doing or making to address your research question(s)?
  - If you are using any datasets, does the needed data already exist?  If so, how much data is available? What does the data look like? If you are just using a few examples for few-shot prompting, how did you select those?
  - Describe your solution to the problem/research question. What model(s) are you using? If you are using few- or zero-shot prompting, what do your prompts look like?
5. __Evaluation__: *Renamed from Experiments section* What experiments will you be running?
  - What are you measuring and why? What evaluation metrics do you plan to use to answer your research question(s)?
  - What are your proposed *baselines*? (That is, what are you comparing your method against?)
  - How do these experiments answer your research questions?
6. __Results__: What did you find from your evaluation?
	- This should be more than just a list of raw numbers. You should explain to the reader how to interpret any graphs or tables you have and describe any trends that you see.
7. __Discussion__: What insights can you take away from the results?
8. __Conclusion__: In CS, this is often just a brief paragraph reminding people what the highlights of your paper were.
9. __References__: Papers are cited correctly in the conference's format and are references in the main text. (Do not number this section.)

In a separate document called `group#-supplement.pdf`, provide the
__LLM Use Statement__: Describe exactly how you used LLMs to generate **parts of your code or content for your paper**. <a href="{{ site.baseurl }}/index.html#using-llms-or-generative-ai" aria-label="LLM course policy">Refer to the syllabus for guidance.</a> If you did not use **any** generated content, please state so. Again, you are not allowed to generate any part of your poster.



### What to Submit
Submit the following to [Blackboard]({{page.submission_link}}):
* `group#-finaldraft.pdf` which is your final paper.
* `group#-poster.pdf` which is your poster.
* `group#-LLM.pdf`, the LLM use statement.


### Grading
<div class="alert alert-warning" markdown="1">

* Poster Content - 5 points ([See description above.](#poster-grading))
* Poster Visuals - 5 points
* Poster Presentation - 5 points
* Results - 5 points - Data is displayed in a clear format and tables/graphs are made to accompany the text.
* Discussion - 5 points - Insights make sense and 
* Tips Integrated - 5 points - All previous tips/recommendations were integrated or adjusted for.
* Complete - 5 points - All sections listed above are included, paper seems cohesive, and paper is in correct format.
* LLM Use Statement - 1 point

Total: 36 points
</div>
