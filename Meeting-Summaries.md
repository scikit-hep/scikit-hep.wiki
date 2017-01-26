# Feb 2, 2017

_Next meeting._


# Jan 26, 2017

* Lots of discussion about the way to go to start integrating Ostap in Scikit-HEP: as a standalone package, which means very little work, or with an integration under skhep/ ... Conclusion not reached. In any case one could start an integration in a branch so that everyone can comment on and contribute.

* Need raised for simple examples of what we would like to do with the Scikit-HEP package. Opinion that it would help us, and the community, focus on how we see the project evolving. Everyone most welcome to put forward suggestions of examples, with code ... One can even write lines of code that still require the actual code called to be written inside skhep - but at least the API would be suggested this way.

* Test coverage (see idea in Manifesto) to be set-up asap.


# Jan 19, 2017

* Date for a first presentation of the project, which happens at a aDIANA/HEP topical meeting, now confirmed for Feb. 27th (resheduled from Feb. 20th).

* Ostap is now mostly in bug-fixes mode. All developments on the side of the LHCb code are ported to the LHCb-agnostic version on GitLab. There are still more tests to prepare as that activity had been paused since Christmas.

* Rootpy got various pull requests dealt with and a version 1.0 is soon to appear. This will be a legacy version. Future developments will then happen on the version (whatever format it will actually be in, still Under discussion) part of the Scikit-HEP project.

* Idea put forward of starting to build the core of Scikit-HEP with root_numpy since it is the package that makes ROOT and the NumPy-based ecosystem talk to each other. Proposal for the way to include root_numpy in Scikit-HEP, with code, in 2 weeks from now. That's the idea/plan.

* Core topic to be discussed in next meeting: datasets and aggregations (since at the core of the project).


# Jan 12, 2017

* Basic idea of Manifesto - all happy and all to contribute with ideas, comments ... and related code ;-).
* First public presentation of the project to happen at DIANA/HEP topical meeting on Feb. 27th. Date OK for everyone (**Action**:just needs confirmation from Noel).
* Suggestion to pick at least one topic to discuss more thoroughly at each team meeting. Apart from the usual round-table, of course. Today it's the Manifesto, essentially.
* Topic and/or subpackage coordination is necessary. Need to finalise identification of at least one person for each. Please update the Manifesto in places where you find your name relevant (We can always re-iterate).
* Integration: Jim and Sasha to coordinate. **Action**: add ideas discussed today (compilation and tests in different platforms, compilers, etc.) in Manifesto. Sacha to look at ROOT installation with conda.
* Code documentation, see comments in Manifesto. Subject for a future meeting.


# Dec 15, 2016

We picked Feb 20 as a date for a first presentation to the DIANA-HEP group (you should have just got an e-mail about that).

We're having troubles with Skype, so switch to Vidyo. Could somebody make a room named "Sciki-HEP"?

Progress from Ostap and clarification on the "aggregations" layer in the diagram on #general.

The next meeting is January 12. Happy holidays!


# Dec 8, 2016

There was a meeting, but I forgot to take minutes.


# Dec 1, 2016

**Jim:**

Ostap is 90℅ standalone-ready, developing nicely in GitLab (will be migrated to GitHub). Forgot to ask about Boost dependence.

Ostap continuous integration works, though simple "compile and run a few scripts" testing should be expanded to a full suite, using Nose.

root_numpy will shed its ROOT dependence soon, Noel is working on modernizing Guy Barrand's ROOT I/O alternative as a default backend.

Noel also has Pythonic MC-generator interfaces for Pythia, FastJet, and Delphes that uses Numpy record arrays and HDF5 instead of LHE files. I think this binary easy of doing things could become a new standard.

Revised the "four pillars" of Dataset, Aggregation, Modeling, and Visualization to include Generators.

We secured the name "root" in PyPI for a pip-based ROOT installer.

I have an example of a type system to help define the idea of a general Dataset. Do what you want with the code; I have similar code in my Femtocode project, but it exists in GitHub (source and wiki) as an illustration of the level of generality I think we should be shooting for.

We didn't talk about logos, but feel free to add one in SVG (try Inkscape, it's great) and we'll touch up and vote some months from now.

Next week, we're moving the meeting to 15 minutes past the hour, rather than on the hour. This puts a hard cut-off of 45 minutes because of other meetings.

**Sasha:**

Vanya removed the Boost dependency from Ostap.

**Jim:**

Wow, that's great! We were thinking that was going to be difficult. I'm glad it's done— that will make user-acceptance easier.


