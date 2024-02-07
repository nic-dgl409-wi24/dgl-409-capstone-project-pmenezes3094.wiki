# PROJECT OVERVIEW

## Overview
Project Abundance is a digital memory tool designed to streamline the capture, storage, and retrieval of information. It acts as an extension of the user's brain, facilitating effortless organization and access to thoughts, ideas, and inspirations.

## Purpose
**Problem Statement:** Creative individuals struggle to efficiently access and organize their thoughts and ideas due to scattered data and time-consuming searches. Valuable ideas often get lost in digital clutter, hindering productivity.
**Solution:** Project Abundance addresses these challenges by providing seamless information capture, storage, and retrieval. It serves as a digital memory tool, enabling users to effortlessly organize and access their digital content.

## Target Audience
The primary audience for Project Abundance comprises creative professionals, including writers, artists, designers, and content creators. Additionally, students, educators, and professionals requiring extensive digital content management may also benefit from Project Abundance.

## Main Problem/Need
The main problem addressed by Project Abundance is the inefficiency of existing tools in organizing and accessing digital content. Creative professionals struggle with scattered data and time-consuming searches, leading to lost ideas and decreased productivity. Project Abundance fulfills the need for a straightforward tool that enables quick and efficient organization of digital information, allowing users to focus more on their creative endeavors.

## USER STORIES
1. **User story 1**: As a creative professional, I want to register on the platform and log into the digital memory so that I can access and organize my digital content seamlessly.
2. **User story 2**: As a forgetful user, I want the option to reset my password in case I forget it, ensuring continued access to my digital memory without any disruptions.
3. **User story 3**: As a user uploading various file types, I want to be able to add and tag my data manually, enabling me to categorize and organize my digital content efficiently.
4. **User story 4**: As a user, I want to delete uploaded data that I no longer need, maintaining a clutter-free and organized digital memory space.
5. **User story 5**: As a user searching for specific content, I want to use keyword search functionality to retrieve relevant data quickly, saving time and enhancing productivity in accessing my digital content.

## FEATURE PRIORITIZATION

### Must-haves:
- User Registration
- User Password Reset
- User first-time login screen
- Add/Upload data
- Search data
- Save textual data to database (text note and links)
- Save multi-media data to database
- Logic to logout from system
- Display search results

### Should-haves:
- Existing data login screen
- Tag data
- Delete data
- Save user details to database while registration
- Retrieve user details and validate while login
- Validate user details while password reset
- Update password details while password reset

### Could-haves:
- Chrome extension for saving data from the web
- Use of API for OCR
- Use of AI for image description generation
- Save password-protected memory
- Save data generated via the Chrome extension to the database
- Save OCR generated data to the database along with the corresponding image
- Associative tagging
- Save image description generated via AI along with the corresponding image
- Logic for password-protected memory
- Logic to retrieve password-protected memory

### Won’t-haves:
- Multi-user database
- File versioning
- Import/export to and from external storage
- Manual and Auto Sync

## WIREFRAMES
![image](https://github.com/nic-dgl409-wi24/dgl-409-capstone-project-pmenezes3094/assets/113142516/f3684ba7-ca9a-4538-a379-e894b436daee)

## DATA MODEL
![image](https://github.com/nic-dgl409-wi24/dgl-409-capstone-project-pmenezes3094/assets/113142516/e9912cfb-0326-4c92-bed3-63e2baed3384)

```mermaid
erDiagram
    USER ||--o{ DATA : "adds/uploads/retrieves"
    USER {
        Int user_id PK
        Char user_firstName
        Char user_lastName
        Varchar user_username
        Varchar user_email
        Varchar user_password
    }
    DATA {
        Int data_id PK
        Char user_id FK
        Enum data_type
        Varchar data_content
        Date data_timestamp
        Varchar data_tag
    }
## TECH STACK

### Hardware
- PC/Mac for Design and Development Activities
- Digital devices for testing
- iPad

### Software Programs
- Freeform: wireframing
- Procreate: notetaking, illustrating and making artwork
- Adobe XD/Figma: documentation and designing
- Adobe Illustrator/Affinity Designer: illustrating and making vector art
- Microsoft Office Suite: assignments, and documentations
- VSCode: development environment
- Xampp/Mamp: local server

### SaaS
- Jira: project management activities
- Github: version control
- Toggle: time tracking

### Cloud
- AWS: cloud server, deployment

### Technologies
- HTML: front-end
- CSS: styling
- Vanilla JavaScript: scripting
- PHP: backend
## DEVELOPMENT TIMELINE

- **MVP Frontend**: 29th Jan – 8th Feb
- **MVP Backend**: 05th Feb – 12th Feb
- **Features Frontend**: 12th Feb – 07th Mar
- **Features Backend**: 12th Mar – 07th Mar
![image](https://github.com/nic-dgl409-wi24/dgl-409-capstone-project-pmenezes3094/assets/113142516/aacaaa13-a608-4a3c-a279-9ad8065fd88c)

## CHALLENGES AND RISKS

- **Risk**: Potential data breaches and unauthorized access.
  **Mitigation**: Implement strong encryption, conduct regular security audits, enforce access controls.
- **Risk**: Challenges in implementing advanced features.
  **Mitigation**: Break tasks into manageable parts, conduct feasibility studies, involve experienced developers.
- **Risk**: Difficulty in user adaptation and negative feedback.
  **Mitigation**: Prioritize user testing, gather feedback iteratively, provide documentation and tutorials for user guidance.

## CONCLUSION

Project Abundance offers a transformative solution for creative professionals, simplifying the management of digital content. By addressing existing inefficiencies, it empowers users to organize and access their ideas effortlessly. I acknowledge potential challenges and risks and am committed to implementing robust security measures and gathering user feedback. With a focus on enhancing productivity and creativity, Project Abundance aims to become the premier digital memory tool for users across diverse domains.
