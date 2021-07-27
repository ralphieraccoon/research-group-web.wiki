
# First Steps

In order to be able to request changes, you first need to [fork](https://docs.github.com/en/get-started/quickstart/fork-a-repo) this repository. Then you can submit a [pull request](https://docs.github.com/en/github/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request) with the edited files.

# Adding Content

The Jekyll site is structured in such a way as to allow for webpages to be generated from static data files and markdown pages.

## Add a Person

Open `people.yml` in the `_data` folder.

Append and save the file with the following text with your own details as instructed below.

```yaml
# add a leading space for legibility.
firstname_surname: # no capitals, underscores for spaces.
    display_name: Your Full Name # capitalised with spaces.
    role: faculty/phd/pdra # add one of these, depending on your position. Faculty for staff, phd for PhD students, pdra for PDRA researchers.
    job: Job Title # optional, add this if you are faculty and want a job title.
    image: img/people/your_profile_picture.extension # this is a url to your profile picture.
    bio: About yourself. # ~100 words about yourself, new lines should be prepended by a tab and two spaces.
```

In the `img/people` folder, add a portrait image of yourself, and edit the value of the `image` key in `people.yml` to the correct url. Using a naming convention of _firstname_surname_ is recommended for housekeeping.


## Add a Publication

Open `publications.yml` in the `_data` folder.

Append and save the file with the following text with your publication's details as instructed below.

```yaml
# add a leading space for legibility.
short_name: # use a memorable identifier with underscores for spaces.
    title: Full Paper Title
    authors:
        - author_1 # id for each author in firstname_lastname format, add or remove lines as needed.
        - author_2 
        - author_3 
    published:
        in: Journal or Conference Name
        when: 2018-10-1 # date published in ISO 8601 format, use the first of the month if unsure of day. 
    bibtex: BibTeX markup # markup for BiBTeX entry. 
    source: url/to/pdf # can point to local pdf copy in 'pdf' folder or to the journal website. 
```

If you want to store a local copy of the publication on the website, place it in the `pdf` folder and edit the value of the `source` key in `publications.yml` to the correct url. 

## Add a Project

In the `_projects` folder, create a new file, `project_name.md`. Open the file in a text editor and add the following to the top of the page.

```yaml
--- # don't remove this line. 
title: Project Title

abstract: Abstract of your project, ~100-200 words, new lines should be prepended by two spaces.

people:
  - name: person_1 # id for each participant in firstname_lastname format, add or remove lines as needed. 
    role: super/cosuper/phd/pdra # add one of these for the role of the participant, super for Supervisor, cosuper for Co-Supervisor, phd for PhD Student, pdra for PDRA researchers. 
  - name: person_2
    role: cosuper
  - name: person_3
    role: phd

publications:
  - publication_1 # id for each publication, add or remove lines as needed.
  - publication_2 
    
last-updated: 2015-05-05 # last time this file was changed in ISO 8601 format. Use day of creation for initial date.
active: true # true if ongoing, false if completed.

layout: project # don't remove this line. 
--- # don't remove this line.
# add a trailing space for legibility.
# markdown content starts here.  
```

After this so-called "front matter", you can add details about your project using [markdown](https://www.markdownguide.org/) syntax. If you wish to store images locally, you can use the `img/projects/` folder, create a subfolder `project_name` and use markdown to embed the image with the `img/projects/project_name/image_name.extension` url. We do not recommend hosting videos directly on this site, GitHub has a small individual file size limit so they would have to be heavily compressed, especially if they are longer than 2-3 minutes. You can embed YouTube videos in markdown files like this:

```html
<iframe width="560" height="315" src="https://www.youtube.com/embed/your_unique_video_id" frameborder="0" allow="autoplay; encrypted-media" allowfullscreen></iframe>
```

This can be copied from YouTube by clicking "share" then "embed video".

# Requesting Layout Changes

Please add an [issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/creating-an-issue) if you have a suggestion about how to make the website better. Or, if you fancy getting stuck in yourself, make a [pull request](https://docs.github.com/en/github/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request)!