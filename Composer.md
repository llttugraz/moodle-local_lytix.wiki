`{
  "name": "lltmoodledev/local_lytix",
  "description": "Composer setup to work on the local_lytix and subplugins",
  "keywords": [
    "main",
    "moodle",
    "lytix",
    "leanring analytics",
    "LA",
    "TU Graz"
  ],
  "require": {
    "moodle/moodle": "4.1.*",
    "llt-moodledev/moodle_docker": "dev-master",
    "llt-plugindev/moodle-tool_configurator": "1.*",
    "llt-plugindev/composer-moodle-installer": "1.*",
    "llt-plugindev/moodle-local_imooxstatus": "1.*",
    "llt-plugindev/moodle-local_coursecompletion": "1.*",
    "llt-plugindev/moodle-local_customcertoverview": "1.*"
  },
  "license": "GPL-3.0-or-later",
  "minimum-stability":"dev",
  "prefer-stable": false,
  "config": {
    "gitlab-domains": [
      "gitlab.tugraz.at"
    ],
    "github-domains": [
      "github.com"
    ],
    "allow-plugins": {
      "llt-plugindev/composer-moodle-installer": true
    }
  },
  "require-dev": {
    "llt-moodledev/moodle_docker": "dev-master",
    "llt-moodledev/moodle-phpstorm_config": "dev-main",

    "llttugraz/moodle-local_lytix" : "dev-main",

    "llttugraz/moodle-lytix_logs": "dev-main",
    "llttugraz/moodle-lytix_helper": "dev-main",
    "llttugraz/moodle-lytix_config": "dev-main",
    "llttugraz/moodle-lytix_planner": "dev-main",
    "llttugraz/moodle-lytix_activity": "dev-main",
    "llttugraz/moodle-lytix_diary": "dev-main",
    "llttugraz/moodle-lytix_timeoverview": "dev-main",
    "llttugraz/moodle-lytix_grademonitor": "dev-main",

    "llt-plugindev-lytix/moodle-lytix_actions": "dev-main",
    "llt-plugindev-lytix/moodle-lytix_completions": "dev-main",
    "llt-plugindev-lytix/moodle-lytix_coursecompl": "dev-main",
    "llt-plugindev-lytix/moodle-lytix_participations": "dev-main"
  },
  "repositories": [
    {"type": "composer", "url": "https://gitlab.tugraz.at/api/v4/group/72/-/packages/composer/packages.json", "only": ["llt-plugindev/composer-moodle-installer"]},

    {"type":"git","url":"git@gitlab.tugraz.at:llt/moodledev/moodle_docker.git","canonical":false},
    {"type":"git","url":"git@gitlab.tugraz.at:llt/moodledev/plugindev/tool_configurator.git","canonical":false},
    {"type":"git","url":"git@gitlab.tugraz.at:llt/moodledev/moodle-phpstorm_config.git","canonical": false},

    {"type":"git","url":"git@gitlab.tugraz.at:llt/moodledev/plugindev/customcertoverview.git","canonical":false},
    {"type":"git","url":"git@gitlab.tugraz.at:llt/moodledev/plugindev/coursecompletion.git","canonical":false},
    {"type":"git","url":"git@gitlab.tugraz.at:llt/moodledev/plugindev/imooxstatus.git","canonical":false},

    {"type":"git","url":"git@github.com:llttugraz/moodle-local_lytix.git","canonical":false},
    {"type":"git","url":"git@github.com:llttugraz/moodle-lytix_logs.git","canonical":false},
    {"type":"git","url":"git@github.com:llttugraz/moodle-lytix_helper.git","canonical":false},
    {"type":"git","url":"git@github.com:llttugraz/moodle-lytix_config.git","canonical":false},
    {"type":"git","url":"git@github.com:llttugraz/moodle-lytix_planner.git","canonical":false},
    {"type":"git","url":"git@github.com:llttugraz/moodle-lytix_activity.git","canonical":false},
    {"type":"git","url":"git@github.com:llttugraz/moodle-lytix_diary.git","canonical":false},
    {"type":"git","url":"git@github.com:llttugraz/moodle-lytix_timeoverview.git","canonical":false},
    {"type":"git","url":"git@github.com:llttugraz/moodle-lytix_grademonitor.git","canonical":false},

    {"type":"git","url":"git@gitlab.tugraz.at:llt/moodledev/plugindev/lytix/lytix_actions.git","canonical":false},
    {"type":"git","url":"git@gitlab.tugraz.at:llt/moodledev/plugindev/lytix/lytix_completions.git","canonical":false},
    {"type":"git","url":"git@gitlab.tugraz.at:llt/moodledev/plugindev/lytix/lytix_coursecompl.git","canonical":false},
    {"type":"git","url":"git@gitlab.tugraz.at:llt/moodledev/plugindev/lytix/lytix_participations.git","canonical":false},

    {
      "type": "package",
      "package": {
        "name": "mdjnelson/moodle-mod_customcert",
        "version": "4.1.1",
        "dist": {
          "url": "https://github.com/mdjnelson/moodle-mod_customcert/archive/refs/tags/v4.1.1.zip",
          "type": "zip"
        },
        "source": {
          "url": "https://github.com/mdjnelson/moodle-mod_customcert.git",
          "type": "vcs",
          "reference": "tags/4.1.1"
        }
      }
    }
  ]
}`