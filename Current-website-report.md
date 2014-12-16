# Current website status report

This web service provides an easy way for website owners to check if their services are accessible (compliant with [WCAG 2.0](http://www.w3.org/TR/WCAG20/)). The website is hosted on [http://cya.azurewebsites.net/](http://cya.azurewebsites.net/). The backend API service is hosted on cya.azure-mobile.net.

![home page screenshot](https://github.com/anyaeats160carrots/Web-Accessibility-Project-Rus/blob/master/images/homeNew.png)

Currently the web service have the following capabilities:
* Users can submit their html/css code on the website and get a list of requirements they do not follow in Russian language. Currently the web service checks for two requirements: [unique id's throughout the document](http://www.w3.org/WAI/WCAG20/quickref/#qr-ensure-compat-parses) and [alt tags for images](http://www.w3.org/WAI/WCAG20/quickref/#qr-text-equiv-all). See [API page](https://github.com/anyaeats160carrots/Web-Accessibility-Project-Rus/wiki/API) for details on the requirements checks.

![submission page screenshot](https://github.com/anyaeats160carrots/Web-Accessibility-Project-Rus/blob/master/images/SubmitN.JPG)

* Users can report inaccessible websites and view the list of reported websites to motivate owners to change their design. The list of websites is stored in the relational database.

![reporting page screenshot](https://github.com/anyaeats160carrots/Web-Accessibility-Project-Rus/blob/master/images/reportingNew.png)

Database schema:

![database diagram](https://github.com/anyaeats160carrots/Web-Accessibility-Project-Rus/blob/master/images/diagram.png)

See [Milestones page](https://github.com/anyaeats160carrots/Web-Accessibility-Project-Rus/wiki/Milestones) for future work.