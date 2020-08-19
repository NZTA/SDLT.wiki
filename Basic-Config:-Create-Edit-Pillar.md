## Creating or Editing a Pillar

The SDLT comes pre-configured with 4 pillars. If you want to create your own you can do, but this will likely require the addition of a new icon that is displayed on the home screen.

Adding new Icons for new Pillars can be done by:
1. Adding icon SVG to: `/themes/sdlt/src/img/Home/`
2. Adding a Pillar type to: `/app/src/Model/Pillar.php`
3. Import Icon and add to switch statement in: `/themes/sdlt/src/js/services/HomeDataService.js`

If you want to add or edit a new pillar, this can be done by accessing the administration panel `http://sdlt-ip/admin` and going to `Questionnaires` on the left hand menu. You should have selected the `Dashboards` tab on the top right, then click on the dashboard listed in the center. Once inside the Dashboard view, you'll be modifying the landing page for the SDLT.

The `Main` tab will allow you to modify the text that is displayed on the landing screen.

The `Pillars` tab will allow you to modify what pillars show up on the landing screen.

The `Tasks` tab will allow you to modify what tasks show up as standalone tasks on the landing screen.

#### Modifying a Pillar
A Pillar is a linking of a Questionnaire to the landing page. You can do this through the `Pillars` tab. Once displayed you will see a list of existing pillars. Clicking inside a pillar will show you the linked questionnaire. You can change the text displayed on the pillar button by modifying the `Label` field and the `Pillar Type` will determine the icon displayed (nothing else).

The `Questionnaire` tab will show you the linked questionnaires. While the SDLT allows you to link multiple questionnaires, only the top one will be accessible to the user.

Alternately, you can click `Questionnaires` on the left menu, then select the `Questionnaires` tab on the top right to see a list of questionnaires in the system. These questionnaires are the only ones that can be linked to a pillar and accessed from the landing page.
 