
Section 1: Introduction and Purpose

          This is a simple Ruby on Rails-based photo sharing application. By clicking on the name link, the user can view images, comments, and other information. This application has a comment part which has pre entered data stored in a SQLite database. The images used for this application is stored in S3 bucket. Docker image of this project created and stored on Docker Hub. This application is deployed and run on AWS EC2 instance using docker image from Docker Hub.The purpose of this application is  to teach the fundamentals of Ruby on Rails application development, database creation with Rails, AWS S3 storage bucket creation and use, Docker Hub familiarization, docker image generation, pushing/pulling docker images to/from Docker Hub, AWS EC2 instance creation, deploying application to AWS EC2 (IaaS), and accessing AWS EC2 instance based running application from public IP.

YouTube URL-

GitHub Wiki Link-

Steps to Create Ruby on Rails Application:

1. Firstly we will Create a new Rails application project

                New Project -> Rails -> application -> add Ruby SDK and Rails version. For database select sqlite3 and then Click Create.

2. We will be Creating three models for user, photo and comment.

                 Go to Tools -> Run Rails Generator -> Name the model.
3. Then go to

                 db->migrate 

Here we can see files generated corresponding to the user, photo and comment. Add the columns you want to add in the database and specify their data type.

4. Create a new data migration file and name it as load_data which will have pre configured data. To add this file go to

                 Tools-> Run Rails Generator -> migration and name it load_data. 

Now you can see there are four migration files in db->migrate.

5. Now Run the migration file by the following command RubyMine IDE:

                  Tools->Run Rake Task -> db:migrate

6. To view tables we have to go to Databases which is on the right then Click on + symbol. 
•   Go to import data sources.

•   Click SQLite

•   Click on Create button.

•   To view go to

	        databases -> Rails PhotoSite development -> schemas -> main -> click users
 
7.Create two controllers for user, and photo and then go to views and crete index.html.erb file for photo and also same for user.

                views -> photo -> index.html.erb. Add the path of S3 bucket URL which contains image.

/user/index - displays a list of all users in the database

/photo/index/id – return a web page displaying all of the photos belonging to that user.







