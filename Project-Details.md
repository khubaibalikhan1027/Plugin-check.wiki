Welcome to the Plugin-check wiki!

Project Overview

Plugin Check is a tool for WordPress plugins, designed to help developers and end users ensure plugins meet the necessary requirements and follow best practices.

For End Users:

1. Static checks: Analyzes plugin code using PHPCodeSniffer or custom logic.
2. Runtime checks: Executes code and runs specific WordPress hooks with the plugin active.
3. Allows customizing checks via identifiers or categories.
4. Continually expanding list of checks for plugin development.

For Developers:

1. Simplifies writing new checks using base classes or custom interfaces.
2. All checks implement Static_Check or Runtime_Check interfaces.
3. Includes comprehensive unit test coverage for all checks.

How to Use Plugin Check

The Plugin Check tool is a WordPress plugin that can be installed on any WordPress site. It is designed to analyze installed plugins and check for best practices. Here's how you can use it:

Installation

1. Clone the repository:
git clone https://github.com/WordPress/plugin-check.git wp-content/plugins/plugin-check
cd wp-content/plugins/plugin-check
composer install
npm install

2. Use the built-in development environment (optional) with Docker:
npm run wp-env start

Using Plugin Check:

WP Admin: Go to Tools > Plugin Check in the admin menu to check installed plugins.
WP-CLI: Use the command:
wp plugin check <plugin-file.php>

Note: Runtime checks require a workaround using the --require argument for WP-CLI.

Repository Details

The Plugin Check repository contains 2114 commits with the most recent commit made 2 days ago. It is licensed under the GPL-2.0 License. The repository has 34 branches, with the default branch being trunk. There are 24 contributors to the project. Currently, there are no official releases. The repository has 0 stars, 0 forks, and a project size of 9.86 MB. It does not have a homepage listed. There are no open or total issues reported in the repository. However, there are 3 pull requests, all of which are open. The repository is marked as archived. The main programming language used in the project is PHP (91%), along with Gherkin and JavaScript.

Technical Documentation

For more detailed technical insights, please refer to the technical documentation.

License

The Plugin Check is licensed under the GNU General Public License v2 or any later version.

Contributing

To contribute to the project, follow these steps:
1. Fork the repository.
2. Clone your fork locally:
git clone https://github.com/your-username/plugin-check.git

3. Install dependencies:
composer install
npm install

4. Create a pull request with your changes.

Additional Information

For any additional information or specific inquiries, please refer to the README file in the repository or contact the project maintainers.


