# Introduction to 3D Tissue Mapping

**When:** April 28th, from 10:00 am-12:00 pm PDT

**Instructors:** Andreas Bueckle ([abueckle@iu.edu](mailto:abueckle@iu.edu), https://andreas-bueckle.com/), Ellen Quardokus (ellenmq@iu.edu)

**Moderator:** Saranya Canchi

**Helpers:** Abhijna Parigi, Marisa Lim, Jose Sanchez, Jeremy Walter, Elizabeth Record 

**Description:** This free 2 hour hands-on workshop will introduce you to tools developed by the Human BioMolecular Atlas Program (HuBMAP) for mapping and registering tissue blocks and sections to 3-dimensional organ models with a Common Coordinate Framework (CCF) system. The workshop will introduce the Registration User Interface (RUI), the Exploration User Interface (EUI), and the Anatomical Structures,Cell Types and Biomarkers (ASCT+B) Tables and Visualization tool.


While we wait to get started --

1. :heavy_check_mark: Have you checked the [pre-workshop resources page](https://github.com/nih-cfde/training-and-engagement/wiki/Resources-for-Workshop-Attendees)?


2. :pencil: Please fill out our pre-workshop survey if you have not already done so! [Click here for survey link](https://forms.gle/g4i8Q9up1RsZYGxG7) 


4. :heavy_check_mark: Some useful videos on concepts covered today!
- [an overview of the HuBMAP consortium](https://www.youtube.com/watch?v=yCh4XnD7rEE) (4:35 mins)
- [an overview of Common Coordinate Framework (CCF) tools](https://www.youtube.com/watch?v=lhZE9cksqvw) (5 mins)
- [an overview on What is an Ontology?](https://www.youtube.com/watch?v=PrLY3Gzj6w4) (13 mins)


## Introductions (20 minutes)

This workshop is a joint effort between the training and engagement team for the [NIH Common Fund Data Ecosystem (CFDE)](https://nih-cfde.org/) and the Common Fund supported Human BioMolecular Atlas Program (HuBMAP). [CFDE](https://nih-cfde.org/) is a project supported by the NIH to increase data reuse and cloud computing for biomedical research.


Goals for today:
- learn about Common Coordinate Framework (CCF)
- learn about Registration User Interface (RUI) 
- learn about Exploration User Interface (EUI)
- learn about Anatomical Structures, Cell Types and Biomarkers (ASCT+B) Tables


### How to ask questions ?

If you have questions at any point:
- Drop them in the chat, or
- Direct messages to the moderator are welcome, or
- Unmute yourself and ask during the workshop

We will be using the :raised_hand: for non verbal communication to gauge participation during the hands-on activities.


### Human BioMolecular Atlas Program (HuBMAP) 

[An overview of the HuBMAP consortium video](https://www.youtube.com/watch?v=yCh4XnD7rEE)

Consortium weblink: https://hubmapconsortium.org/#


> It takes trillions of cells to build a human adult, and how those cells interact, connect, and arrange into tissues has a direct effect on our health. **HuBMAP** (the Human BioMolecular Atlas Program) will create the next generation of molecular analysis technologies and computational tools, enabling the generation of foundational 3D tissue maps and construction of an atlas of the function and relationships among cells in the human body. These maps and atlas can lead us to a better understanding of how the relationships among our cells affects our health.

## Why Common Coordinate Framework (CCF) ?

What is it? 
CCF portal link: https://hubmapconsortium.github.io/ccf/index.html

### Talk about the CCF Ontology

[An overview on What is an Ontology? video](https://www.youtube.com/watch?v=PrLY3Gzj6w4)

Go to https://hubmapconsortium.github.io/ccf/pages/ccf-ontology.html
and show the connection between the different scales of data/ given organ

**Instructor Switch !**

### Talk about CCF 3D Reference Object Library  (10 minutes)
Go to https://hubmapconsortium.github.io/ccf/pages/ccf-3d-reference-library.html

Show the 3D reference objects for the 11 organs. 

Babylon.js: https://sandbox.babylonjs.com/

## Registration User Interface (RUI)  (25 minutes)

The RUI can be used to register tissue blocks to the HuBMAP database or to learn about the 3-dimensional context of tissue blocks within organs.

go to https://hubmapconsortium.github.io/ccf-ui/rui/

[RUI Usage SOP](https://docs.google.com/document/d/11jKl__ltdDO3PBMHgHpZnIcZTNuxGUpX_94l6CtTP2I/edit#heading=h.nv7x9k27pgo8) (point #2 under "Versions of the Registration User Interface" contains information how to use the tool as a non-HuBMAP user)

5 organs available now, with a total of 11 to be available around the end of May 2021 !
- Large Intestine
- Heart
- Kidney (Left)
- Kidney (Right)
- Spleen

Each of the organs currently available in the RUI represent a ‘problem set’ of issues or commonalities with other organ systems.

We will demo the system by creating a tissue block to:
 - showcase the different views along with 3D view
 - create and download a JSON file
 - reload the downloaded file to bring up previously registered coordinates
 - share the workshop demo file to participants to use for ASCT+B tables demo

### Hands-on activity (~15 minutes)

**For any organ of choice, create a tissue block that encompasses at least three Anatomical Structural Tags and bisects one of the common extraction sites for that organ.**


Note: Ensure to download the tissue blocks to use later for bonus exercise.



## Exploration User Interface (15 minutes)

- [EUI](https://portal.hubmapconsortium.org/ccf-eui)
- [HuBMAP Assay Glossary](https://hubmapconsortium.org/assay-glossary/)

#### Overall Workflow:

- Click on [EUI](https://portal.hubmapconsortium.org/ccf-eui)
- Highlight the different features:
   - Filters based on demography, Assays or Tissue Providers
   - Clicking on the indented list on the left gives overall summary for the organ. Clicking on the organ in the list, updates the data boxes on top and on right. However, you still see all the organs.
   - Clicking the organ in the indented list also preselects all the tissue blocks for that organ. Typically unselected tissue blocks are whitish changing to blue whne you hover over them or are selected. They all apprear blue if preselected and change to a light blue shade on hover or select.
   - Clicking on organ icon on top removes the organ from view in the 3D body model. 
- Use mouse scroll to zoom in and out and rotate the 3D bodies
   - Use this feature to rotate to posterior view and zoom in on kidney's in the female body
- Showcase the multiple tissue blocks and the associated data
   - You can either click on the tissue block to select the data associated with it or check any data box to select a tissue block
   - Click on the block on right kidney (Male, Age 48, BMI 35.3) and look at donor and data files. Show the AF, PAS and MALDI images.
     - What wavelengths of light are emitted by the DAPI, eGFP and dsRed channels?
     - What is autofluorescence (AF) and how is it used?
     - Explain the Periodic Acid-Schiff (PAS) histology stained image
     - Explain what the different options are for channels in MALDI-IMS image; each "image" is composed of
        charge-to-mass ratios that can be translated into specific lipids via the LipidMAPs database.
   - Click on the block on left kidney  and look at donor and data files. 
      - showcase the use of filters to view specific assays (Female sex, and Assays --> PAS, AF, MALDI)
      - Select a block from left kidney (Female, Age 66, BMI 25.4) and show the different data images
      
**EUI build with SPARC data: [Link](https://6082db135a4cc552e6ae074d--hubmap-ccf-ui.netlify.app/)**

**Instructor Switch !**

## Anatomical Structure Mapping (20 minutes)

The underlying mapping of anatomical structures found in the RUI is defined by the **Anatomical Structure, Cell Types and Biomarkers (ASCT+B) Tables**.

Load the JSON file back into RUI (the workshop demo file based on Right kidney) and pull the Anatomical Structure Tags. 

Go to the ASCT+B reporter, which is a web based visualization render of the tables: https://hubmapconsortium.github.io/ccf-asct-reporter/ and click on Visualization, scroll down and select "kidney"

1. Search for **renal medulla** --> show all the related Functional Tissue Units (FTUs)
    - note this sub structure has no cell type and biomarker information
2. Search for **kidney capsule**   --> clicking on the node highlights the associated cell type and biomarkers which can be explored further
   - note Foxd1 is a Kidney specific Transcription Factor
3. Select "indented list" from the toolbar--> explore the anatomical structures
4. Select "report" from the toolbar--> save the report and open it in Excel to explore the details
5. Select "data tables" from the toolbar (this brings you to the ASCT+B table used for the Reporter visualization)
   
### Bonus hands-on activity 


Exercise 1:

Upload the tissue block registration file you created in the hands-on activity. Pick any two Anatomical Structural Tags and explore them in the ASCT+B Reporter by selecting the appropriate organ. Do all of them have cell type and biomarker information ?


Exercise 2:

Compare your own data or data from a published paper for one of the organs with a v1 Master table (i.e. cell types with associated biomarkers). To do this, copy the column header format for cell types and for biomarkers and fill them in with your data; make the Google sheet publically shareable.  Use the "Compare" feature to compare it to the Master tables?

Note how your data compares to what exists in the Master tables. 



## How can you engage with HuBMAP ?


- [Overview of the CCF ASCT+B Tables](https://hubmapconsortium.github.io/ccf/pages/ccf-anatomical-structures.html)
- [Contributions to CCF ASCT+B Tables](https://iu.co1.qualtrics.com/jfe/form/SV_bpaBhIr8XfdiNRH)
- [Visible Human Massive Open Online Course (VHMOOC)](https://expand.iu.edu/browse/sice/cns/courses/hubmap-visible-human-mooc)
- [Sign up for HuBMAP mailing list](https://hubmapconsortium.org/hubmap-mailing-list/)
- [HuBMAP website](https://hubmapconsortium.org/)
- Questions about the tools presented here today? contact: infoccf@indiana.edu


## Q&A


:pencil: Please fill out our post-workshop survey! We use the feedback to help improve our training materials and future workshops. [Click here for survey link !](https://forms.gle/gW3j3dwUhuTcdMSZ7)


Questions?

### Resources

The youtube videos are part of a larger playlist, click [here](https://www.youtube.com/watch?v=yCh4XnD7rEE&list=PLuJUUASr8daNUIGpZRgp1bVC12kODL6pv&ab_channel=HuBMAPConsortium) to watch them all!

Check our [FAQs and discussion board](https://github.com/nih-cfde/training-and-engagement/discussions/categories/common-fund-tools) on tools and topics from this workshop and more!



Links for Moderator to share:

- Pre-workshop resources wiki: https://github.com/nih-cfde/training-and-engagement/wiki/Resources-for-Workshop-Attendees
- Workshop notes: https://hackmd.io/NtpUExqqT2ScOeybV5nTgA?view
- Pre-workshop survey: https://forms.gle/g4i8Q9up1RsZYGxG7
- HuBMAP Consortium: https://hubmapconsortium.org/#
- CCF Portal Link: https://hubmapconsortium.github.io/ccf/index.html
- CCF 3D Reference Object Library: https://hubmapconsortium.github.io/ccf/pages/ccf-3d-reference-library.html
- Babylon.js: https://sandbox.babylonjs.com/
- RUI: https://hubmapconsortium.github.io/ccf-ui/rui/
- EUI: https://portal.hubmapconsortium.org/ccf-eui
- ASCT+B Reporter: https://hubmapconsortium.github.io/ccf-asct-reporter/
- Post-workshop survey:https://forms.gle/gW3j3dwUhuTcdMSZ7
- CFDE upcoming workshops: https://www.nih-cfde.org/events/
- CFDE training website: https://training.nih-cfde.org/en/latest/ 





