## Mapping several sites to your local homestead folder

- Head on to your Homestead folder and open `Homestead.yaml` on your code editor.
- Find the part where `folders` are mapped to `sites`. 

  This would look something like:

```
folders:
    - map: ~/homestead_projects/my_project
      to: /home/vagrant/homestead_projects/my_project
      type: nfs
sites:
    - map: my_project.test
      to: /home/vagrant/homestead_projects/my_project
      type: statamic
```

Essentially these lines map your local folder to your local dev url. If you need to add another site, this would look like:

```
folders:
    - map: ~/homestead_projects/my_project
      to: /home/vagrant/homestead_projects/my_project
      type: nfs
    - map: ~/homestead_projects/my_second_project
      to: /home/vagrant/homestead_projects/my_second_project
      type: nfs
sites:
    - map: my_project.test
      to: /home/vagrant/homestead_projects/my_project
      type: statamic
    - map: my_second_project.test
      to: /home/vagrant/homestead_projects/my_second_project
      type: statamic
```
