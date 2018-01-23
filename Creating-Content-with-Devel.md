To build a site it is useful to have data in the system to work with. Rather than manually create data or use real data, content can be generated automatically.

1. Install [Devel](https://ftp.drupal.org/files/projects/devel-8.x-1.2.tar.gz) module
1. Enable:
    * Devel
    * Devel generate
1. Navigate to **Configuration** and then **Generate Content** in the new **Development** section added by **devel**
1. Select the content types to generate content for
1. Configure options for generating nodes
1. Click **Generate**
1. Navigate to **Content** to view generated nodes.

## Delete generated content
*** WARNING: This will delete _all_ content, including any real data, from the selected content types. Make sure you don't have real data which should be kept before running this ***
1. In the **Generate content** screen, select the content types to delete data from
1. Check the **Delete all content...**
1. Set the **How many nodes would you like to generate?** to **0**