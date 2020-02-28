# Ace by DAISY App, user guide for the accessibility metadata editor

## Introduction

Please make sure to take a look at the ["quick start" user guide](https://github.com/daisy/ace-gui/wiki/Quick-Start).

Note that the "metadata editor" feature is not available in the official v`1.0.1` release yet. Please visit the GitHub [release page](https://github.com/daisy/ace-gui/releases) in order to download the latest application installer labelled "continuous test build (prerelease)" specific to your platform (Windows, OSX / MacOS, or Linux).

For example, the downloadable "assets" in the `[latest-windows]` section contains the file `Ace.by.DAISY.Setup.1.0.2-alpha.1.57.exe` (the build number `1.57` may have incremented since the time of writing this article).

## Workflow (screenshots)

### Accessibility evaluation, unzipped EPUB

![screenshot 11](https://raw.githubusercontent.com/daisy/ace-gui/master/doc/AceApp_MetaDataEditor_11.png)

Ace App can run accessibility evaluations on a packaged / zipped EPUB, as well as on a unpackaged / unzipped publication (i.e. a folder). In the former case, Ace App will unzip the EPUB package into a temporary folder, in order to perform the accessibility checks on individual publication resources. Note that ; as shown in the screenshot above ; this temporary folder also contains the most recent report (JSON, HTML and other "data" files, which can be saved as a zip file using the "export" function in Ace App). In the latter case (i.e. the EPUB is already unzipped), Ace App runs the accessibility checks directly from the unpackaged publication.

In this test / pre-release build of Ace App, the filesystem explorer is automatically open so that advanced users (early adopters / testers) can take a look at the publication contents (for example, to update the ISBN/identifier according to the changes made to accessibility metadata). In a future release, Ace App will provide a function to automatically zip the publication back into a single EPUB file.

### Accessibility metadata in the publication's OPF file (XML)

![screenshot 12](https://raw.githubusercontent.com/daisy/ace-gui/master/doc/AceApp_MetaDataEditor_12.png)

Ace App will edit metadata directly inside the publication's OPF file (XML syntax). The screenshot above shows the file named `package.opf`, and the screenshot below shows the default metadata it contains.

![screenshot 14](https://raw.githubusercontent.com/daisy/ace-gui/master/doc/AceApp_MetaDataEditor_14.png)

Once metadata is edited from the Ace App user interface, changes are reflected in the OPF / XML file, as shown in the screenshot below.

![screenshot 16](https://raw.githubusercontent.com/daisy/ace-gui/master/doc/AceApp_MetaDataEditor_16.png)

The screenshot below shows the exact same metadata in the Ace App user interface (much simpler/friendlier to manipulate than the raw XML code!)

![screenshot 15](https://raw.githubusercontent.com/daisy/ace-gui/master/doc/AceApp_MetaDataEditor_15.png)

So, let's now walk through the relevant workflow steps.

### Accessibility evaluation report

![screenshot 10](https://raw.githubusercontent.com/daisy/ace-gui/master/doc/AceApp_MetaDataEditor_10.png)

As the screenshot above shows, the "violations" tab can be used to discover metadata-related issues, by setting the filter to the "EPUB" category, and by sorting the "Rule" column alphabetically to group together the rows where the label starts with "metadata-".

![screenshot 1](https://raw.githubusercontent.com/daisy/ace-gui/master/doc/AceApp_MetaDataEditor_01.png)

The metadata tab gives more detailed insight, and the "accessibility" column can be used to identify which metadata items are present (here in this example, none).

![screenshot 2](https://raw.githubusercontent.com/daisy/ace-gui/master/doc/AceApp_MetaDataEditor_02.png)

Scrolling down to the bottom of the page reveals the summary of issues found, such as missing accessibility metadata (required ones are marked as "serious" violations, recommended ones as "moderate" violations). The "edit" button will open the metadata editor (which is a modal popup dialog).

### The metadata editor popup modal dialog

![screenshot 3](https://raw.githubusercontent.com/daisy/ace-gui/master/doc/AceApp_MetaDataEditor_03.png)

As shown in the screenshot above, a link to the DAISY Knowledge Base is provided to assist users when editing accessibility-related metadata. The rows highlighted in red help pin-point invalid metadata. Here for example, there are missing items, either required ones ("serious" violations) or recommended ones ("moderate" violations).

![screenshot 4](https://raw.githubusercontent.com/daisy/ace-gui/master/doc/AceApp_MetaDataEditor_04.png)

Some metadata fields have predefined values, in which case a list of options is automatically presented to assist the user when editing metadata, using one or multiple values per field (e.g. `accessMode` which accepts several comma-separated tokens, in its raw XML form).

![screenshot 5](https://raw.githubusercontent.com/daisy/ace-gui/master/doc/AceApp_MetaDataEditor_05.png)

![screenshot 6](https://raw.githubusercontent.com/daisy/ace-gui/master/doc/AceApp_MetaDataEditor_06.png)

The two screenshots above demonstrate adding two distinct tokens for the `accessMode` metadata property.

![screenshot 7](https://raw.githubusercontent.com/daisy/ace-gui/master/doc/AceApp_MetaDataEditor_07.png)

![screenshot 8](https://raw.githubusercontent.com/daisy/ace-gui/master/doc/AceApp_MetaDataEditor_08.png)

The two screenshots above show how the bottom selector (i.e. pull-down list of predefined metadata items) can be used to add other metadata properties, such as another `accessMode`. The screenshot below shows a different type of field, here the multiline text input for the "accessibility summary".

![screenshot 9](https://raw.githubusercontent.com/daisy/ace-gui/master/doc/AceApp_MetaDataEditor_09.png)

This is the end of this "quick start" guide.