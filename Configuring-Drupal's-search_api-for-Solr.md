Assuming you have these settings in your vlad/settings.yml:

`solr_install: true`

`drupal_solr_package: "search_api_solr"`

Then configure your Drupal site at /admin/config/search/search_api to use the Solr server at http://localhost:8081/solr/vlad e.g.:

* HTTP protocol: http
* Solr host: localhost
* Solr port: 8081
* Solr path: /solr/vlad
