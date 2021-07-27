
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
    role: faculty/phd/pdra # add one of these three, depending on your position.
    job: Job Title # optional, add this if you are faculty and want a job title.
    image: img/people/your_profile_picture.extension # this is a url to your profile picture.
    bio: About yourself. # ~100 words about yourself.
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

# Requesting Layout Changes

Please add an [issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/creating-an-issue) if you have a suggestion about how to make the website better. Or, if you fancy getting stuck in yourself, make a [pull request](https://docs.github.com/en/github/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request)!