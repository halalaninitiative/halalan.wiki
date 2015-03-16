

# Installation #

## Requirements ##

  * a web server
    * To remove `index.php` in the URL, follow the instruction in the [CodeIgniter User Guide](http://codeigniter.com/user_guide/general/urls.html).
    * Also update `$config['index_page']` in `system/application/config/config.php` to blank.
  * PHP 5 or greater
    * Should you wish to use CAPTCHAs, pictures, and logos, you will need GD 2 or greater.
  * MySQL 5 or greater
  * a web browser with cookies and JavaScript enabled

## How to Install ##

  * Download Halalan and unpack it in a folder that is accessible by the web server.
  * Create a database.
  * Open `system/application/config/database.php` and change the settings as necessary.
  * Go to the Halalan URL + install (e.g., `http://localhost/halalan/install`).
  * Choose your preferred settings (see the next subsection for more information).
  * Copy the generated configuration to `system/application/config/halalan.php`
  * Change the permission of the following folders to be writable by the web server: `public/captcha/`, `public/uploads/logos/`, `public/uploads/pictures/`, `public/uploads/csvs/`.  This step is necessary only if you plan to use CAPTCHAs, logos, pictures, and importing of voters respectively.

## Configuration ##

  * base\_url
    * This defines the URL of Halalan.
    * Must have a trailing slash.
  * pin
    * This prompts Halalan to ask the voter for a PIN before the final submission of votes.  It accepts `TRUE` or `FALSE` as its value.
  * password\_pin\_generation
    * This defines the method of delivery for the pin and the password. It accepts `web` or `email` as its value. When this is set to `web`, the pin and the password will be displayed on the admin web interface. If set to `email`, the pin and the password will be emailed directly to the voter. Correct configuration of a mail server is required. It can be found at `system/application/config/email.php`.
  * password\_pin\_characters
    * This defines the allowed characters for the pin and the password.
  * password\_length
    * This defines the length of the password.
  * pin\_length
    * This defines the length of the pin.
  * captcha
    * This prompts Halalan to ask the voter to correctly enter a displayed CAPTCHA before the final submission of votes. It accepts `TRUE` or `FALSE` as its value.
  * captcha\_length
    * This defines the length of the CAPTCHA word.
  * show\_candidate\_details
    * This defines the displaying of candidate details in the ballot and results page. It accepts `TRUE` or `FALSE` as its value.
  * generate\_image\_trail
    * This defines the generation of image trails.  It accepts `TRUE` or `FALSE` as its value.  Image trails are images that contain the votes of the voters which can be compared to the votes in the database for verification purposes.
  * image\_trail\_path
    * This defines the path of the image trails.  Make sure that the path is writable by the web server but NOT accessible through the web browser.  It is highly recommended that the path is outside the web server's usual folders like `/var/www/`, `/srv/`, `/home/<username>/public_html/`, etc.
    * Must have a trailing slash.

# Usage #

## Administrator ##

  * Log in can be found at the Halalan URL + `index.php/gate/admin` (e.g., `http://localhost/halalan/index.php/gate/admin`).
  * Or Halalan URL + `gate/admin` if you remove `index.php`.

### Election Management ###

  * Elections
    1. Adding an Election
      * Election is required.
      * Parent is optional.
        * A parent election is connected to its children elections in the way that starting/stopping it and showing/hiding its results will also change these options for its children elections.
    1. Editing an Election
    1. Deleting an Election
      * An election that has a position under it cannot be deleted.

  * Positions
    1. Adding a Position
      * Position is required.
      * Description is optional.
      * A maximum number of candidates for the position must be supplied (e.g., 1 Chairperson, 1 Vice Chairperson, 12 Councilors).
      * Ordinality must be supplied for the arrangement of the positions.  The lower the number, the higher it appears on the ballot.
      * Choose whether voters can abstain or not for this position.
      * Position Types
        1. General
          * This position can be voted for by everybody (e.g., Student Council President).
        1. Specific
          * This position has a specific audience (e.g., Batch Representative, College of Science Representative).
      * Choose in which elections this position can be used.
    1. Editing a Position
    1. Deleting a Position
      * A position that has candidates running for it cannot be deleted.
  * Parties
    1. Adding a Party
      * Party is required.
      * Alias is optional but recommended.
      * Description and logo are optional.
      * Choose in which elections this party can be used.
    1. Editing a Party
    1. Deleting a Party
      * A party that has candidates under it cannot be deleted.
  * Candidates
    1. Adding a Candidate
      * The complete name of the candidate is required.
      * Alias, description, picture, and party are optional.
      * Election and position must be provided.
    1. Editing a Candidate
    1. Deleting a Candidate
      * A candidate that has received votes can not be deleted.
  * Blocks
    1. Adding a Block
      * Block is required.
      * Choose the elections and positions that this block is eligible to vote.
    1. Editing a Block
    1. Deleting a Block
      * A block that has voters under it cannot be deleted.
  * Voters
    1. Adding a Voter
      * Complete name and username/email address are required.
      * Choose the block that this voter belongs to.
      * If you chose email during the installation, the password and pin will be delivered to the voter's email address.
      * If you chose web during the installation, the password and pin will be generated right after you press the Add Voter button.
    1. Editing a Voter
      * Password and/or pin can be regenerated.
    1. Deleting a Voter
      * Voters who have voted can not be deleted.
    1. Importing Voters
      * Choose the block that the imported voters belong to.
      * Files to be imported should be in the following CSV formats:
        1. Using the Web option (Username,Last Name,First Name).
        1. Using the Email option (Email,Last Name,First Name).
    1. Exporting Voters
      * Choose what information you would like to include in your export file: password, pin, votes, voting status.
      * This can be used for batch generation of passwords when using the web option.

### Administration Options ###

  * Election Status
    1. Running
      * The election is underway.
      * Admin can no longer make changes to the election.
      * Voters can now log in.
      * Results are hidden.
    1. Not Running
      * The election is stopped.
      * Admin can make changes to the election.
      * Voters can log in but no ballots are shown.
      * Results can be shown.
  * Results
    * Results can only be published when the election is not running.
    * Results will automatically be hidden when the election status is set to running.
    * A link to the results can be found in the log in page.
  * Password Regeneration
    * Passwords and pins can be regenerated through the Regeneration Box when the election is running.

## Voter ##

  * Log in can be found at the Halalan URL + `index.php/gate/voter` (e.g., `http://localhost/halalan/index.php/gate/voter`).
  * Or Halalan URL + `gate/voter` if you remove `index.php`.

### Voting ###

  * Password will be provided either through email or given by election officials.
  * Mark the appropriate check box of the candidate that you wish to vote.
  * Each position has a maximum number of candidates that you can vote for which can be found beside the position name.
  * If you do not wish to vote on a particular position, choose abstain.

### Confirmation ###

  * Review votes.
  * Input the CAPTCHA (if enabled).
  * Input the PIN (if enabled).
  * Once you have completed this step, you will be automatically logged out.

### Paper Trail ###

  * After voting, you may log-in again to print out your ballot or download your image trail.

## Recap ##

Just a quick sample election run.

  * Administrator
    * Install and configure Halalan.
    * Add all necessary elections, positions, parties, candidates, blocks, and voters
    * Set the election status to Running.
    * If necessary, passwords and pins can be regenerated.
  * Voter
    * Vote!
  * Administrator
    * After the election period has expired, set the election status to Not Running and publish the results.
    * Log out and proclaim the winners.

# About #

## Halalan ##

Halalan is an open-source voting system designed for student elections. It aims to automate the manual processes of elections such as counting, archiving, and voting. It is designed to be easy-to-use and secure.It is currently being developed and maintained by the UP Linux Users’ Group (UnPLUG), a student organization from the University of the Philippines Diliman.

**Objectives:**
  * Develop an easy-to-use and secure voting system for student elections to lower their costs and make them run efficiently.
  * Prove that the result of a computerized election is valid and trustworthy.
  * Increase voters turnout by providing a convenient way to vote.

```
Halalan is free software: you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

Halalan is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with Halalan.  If not, see <http://www.gnu.org/licenses/>.
```

## University of the Philippines Linux Users' Group ##

**Persistence!**

The University of the Philippines Linux Users’ Group (UnPLUG) is a duly recognized student organization dedicated in promoting the use of Free and Open Source Software (FOSS) and in advocating FOSS philosophy through seminars, trainings, and software development.

**Profile**

The idea of openly sharing software source codes, knowledge, and ideas to the people that need them is an antithesis, and a natural opponent, to the current trend of big software companies to horde and hide the code, therefore monopolizing the software market, and making the public believe that software solutions could only come from one source, and could only come at a high price. This reflects that aside from the technical aspects of computers, computer-related technologies and software development, UnPLUG also concerns itself with the political, economic, and social issues, such as digital imperialism and monopoly, the FOSS movement, and the benefits that computers and automation would bring to the people.

Despite its geek nature, UnPLUG welcomes students who have the passion and dedication to provide service to the University and to the Filipino people.

## Contact Us ##

For more information, general discussion. and announcements, visit us in our mailing list. Bug reports, support requests, patches, and feature requests are also accommodated. Visit us here:

http://groups.google.com/group/halalan

For the latest news on Halalan development, visit our development mailing list:

http://groups.google.com/group/halalan-dev

For information and discussion about FOSS, you can join UnPLUG's Community Mailing list here:

http://groups.google.com/group/unplug-community

If you have used Halalan in your elections, we would appreciate it greatly if you could email the details to halalan at uplug dot org.