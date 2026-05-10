# Student Innovation Project Management System

A comprehensive database management system designed to organize and monitor student-led innovation projects within university environments.

## 📋 Project Overview

This project presents the design and implementation of a Student Innovation Project Management System aimed at organizing and monitoring student-led innovation projects within a university environment. The system addresses challenges such as tracking multiple projects, supervising teams efficiently, and documenting participation in innovation events.

## 🎯 Problem Statement

In many educational institutions, project data is not centrally managed, which makes monitoring and evaluation difficult. Universities face challenges in:
- Tracking project progress across multiple teams
- Supervising teams efficiently
- Documenting participation in innovation events
- Managing scattered or unorganized records

## ✨ Solution & Features

Our system solves these problems by centralizing all project-related data in a relational database with the following features:

- **Centralized Data Management**: All project information stored in one structured database
- **Team Management**: Organize students into teams with defined roles
- **Project Tracking**: Monitor projects through different stages (Idea, In Progress, Completed)
- **Supervisor Assignment**: Link projects with academic supervisors
- **Event Documentation**: Record project presentations at innovation events
- **Progress Monitoring**: Easy tracking and reporting capabilities
- **Improved Supervision**: Enhanced transparency and efficiency

## 🗄️ Database Design

### Entities

The system consists of 7 tables (5 main entities + 2 associative entities):

1. **Student** - Stores student information
2. **Team** - Manages team structure and leadership
3. **Project** - Tracks innovation projects and their stages
4. **Supervisor** - Academic supervisors information
5. **Event** - Innovation events and presentations
6. **Student_Team** - Associative entity (resolves M:N relationship between Student and Team)
7. **Project_Event** - Associative entity (resolves M:N relationship between Project and Event)

### Relationships

- **Student ↔ Team**: Many-to-Many (A student can join multiple teams, and each team can include multiple students)
- **Team → Project**: One-to-Many (A team can work on multiple projects, but each project belongs to one team)
- **Supervisor → Project**: One-to-Many (A supervisor can supervise multiple projects, but each project has one supervisor)
- **Project ↔ Event**: Many-to-Many (A project can be presented in multiple events, and each event can host multiple projects)

### Schema Details

#### Student Table
- Student_ID (PK) - Number(10)
- Student_Name - Varchar2(100) [NOT NULL]
- Email - Varchar2(30) [UNIQUE]
- Phone - Varchar2(20)
- Major - Varchar2(80)

#### Team Table
- Team_ID (PK) - Number(10)
- Team_Name - Varchar2(100) [NOT NULL]
- Leader_Name - Varchar2(100) [NOT NULL]

#### Supervisor Table
- Supervisor_ID (PK) - Number(10)
- Supervisor_Name - Varchar2(100) [NOT NULL]
- Email - Varchar2(30)
- Department - Varchar2(80)

#### Project Table
- Project_ID (PK) - Number(10)
- Project_Title - Varchar2(150)
- Stage - Varchar2(20) [NOT NULL] [CHECK: IDEA, IN_PROGRESS, COMPLETED]
- Project_Description - Varchar2(500)
- Team_ID (FK) - Number(10) [NOT NULL] → References Team(Team_ID)
- Supervisor_ID (FK) - Number(10) [NOT NULL] → References Supervisor(Supervisor_ID)

#### Event Table
- Event_ID (PK) - Number(10)
- Event_Title - Varchar2(120) [NOT NULL]
- Location - Varchar2(120)

#### Student_Team Table
- Student_ID (FK) - Number(10) → References Student(Student_ID)
- Team_ID (FK) - Number(10) → References Team(Team_ID)
- Role - Varchar2(30)
- **Primary Key**: (Student_ID, Team_ID)

#### Project_Event Table
- Project_ID (FK) - Number(10) → References Project(Project_ID)
- Event_ID (FK) - Number(10) → References Event(Event_ID)
- Presentation_Date - Date
- **Primary Key**: (Project_ID, Event_ID)

## 🛠️ Technologies Used

- **Database**: Oracle Database
- **Language**: SQL
- **Implementation**: DDL (Data Definition Language), DML (Data Manipulation Language)
- **Design Methodology**: Entity-Relationship Model (ERD)
- **Interface**: Command Line (CMD)


## Authors
- Zaina Akram Hassouna
- Sara Ahmad AlShurafa
