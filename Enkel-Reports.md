# Week 1
________________________________________
In the first week of discussions, our main focus was to define the project's direction. We brainstormed various ideas and initially contemplated creating a SaaS app for managing hotels and complexes. Eventually, we settled on developing a platform resembling Airbnb, which would specialize in listing hotels and rentals. We also briefly deliberated on the approach we would adopt to move forward with the project.

# Week 2
________________________________________
As the leader of the group, I have prioritized establishing a horizontal power structure to ensure equal participation and input from all members in the decision-making process. To achieve this, I have implemented a task allocation approach based on a "task pool" concept. Rather than assigning tasks directly to individuals, I have provided a pool of tasks from which members can voluntarily choose and contribute to based on their interests and capabilities.

# Week 3
________________________________________
My main area of focus has been on the coding aspect of the project, primarily responsible for implementing the technical aspects of the system. This has allowed other members of the group to take the lead in determining and shaping the business logic of the application, with minimal input from my side. Additionally, I have taken charge of setting up the general architecture of the project, leveraging the capabilities of .NET 7 to design the backend architecture. This involved tasks such as initializing the project, creating essential entities, repositories, and services that are vital for supporting the overall business logic and functionality of the application. By establishing a solid foundation and implementing the necessary technical components, I have contributed to creating a robust backend structure for our project.

# Week 4
________________________________________
Up till this point, only the backend repository has been implemented. The backend is a .Net 7.0 API with multiple dependencies, using Microsoft SQL for the database. 
Main dependencies of the backend include:
● Autofac - a dependency injection framework for .Net 
● DTOs using AutoMapper - a simple way to control mapping inside our backend
● Serilog - for logging of API operations
● JWT authentication with custom policies

# # Week 5
________________________________________
As for the architecture of the project, the current standard of N-Teir architecture and the repository pattern were followed. Most of the operations on the database are operated asynchronous to maximize efficiency.
As for the code regarding actual operations, most of this code was done in a collaborative manner with overseeing by me for efficiency, non-standard practices and mistakes. Any code done entirely by me has either been written with other members present, or explained after the fact, to maximize inclusion in and understanding of the project.
As a small addition, all repository methods have been documented in-code for most IDE quick method explanations.

# Week 6
________________________________________
MIDTERM WEEK

# Week 7
________________________________________
This week, I commenced work on the frontend of the project, taking the initial steps towards its development. The frontend technology stack we have chosen for CheckInn includes React, a widely adopted JavaScript library for building user interfaces. Additionally, we may incorporate other libraries or frameworks as needed to enhance the functionality and aesthetics of the application. For instance, we might utilize React Router for handling routing, Redux for state management, or Material-UI for UI components.

# Week 8
________________________________________
During this week, I focused on creating the homepage of CheckInn, basing it on the sketches that were previously designed by Klevi. By translating these sketches into actual frontend code, I took the first step in bringing the envisioned user interface to life. This involved structuring the layout, implementing interactive elements, and incorporating any necessary styling or design elements. By establishing the homepage, we provide users with a starting point for their experience within the application, setting the stage for further frontend development.

# Week 9
________________________________________
During this week, I made significant progress in the frontend development of the project. I successfully completed the implementation of the signup and signin form, providing users with a seamless experience to create an account or log in to the application. This involved designing and integrating the necessary input fields, validation logic, and authentication mechanisms to ensure a secure and user-friendly login process.
Additionally, I also finalized the hotel registration form and card. This allows hotel owners or hosts to easily register their properties on the platform. The registration form collects relevant information about the hotel, such as its name, location, amenities, and pricing details. The corresponding card provides a concise and visually appealing representation of the registered hotel, displaying key information that would be relevant to potential guests.
By completing these key components, I have made significant strides in the frontend development, ensuring that essential functionalities, such as user signup/signin and hotel registration, are in place. These accomplishments lay a solid foundation for further frontend work and contribute to the overall user experience of the application.

# Week 10
________________________________________
Throughout this week, I dedicated my efforts to advancing the frontend development of the project. I focused on implementing crucial features such as the search functionality, listing display, and filtering options.
Firstly, I worked on developing the search functionality, allowing users to input their desired criteria and retrieve relevant results. This involved designing and integrating search input fields, implementing search algorithms, and fetching data from the backend to display matching listings.
Additionally, I created the listing display, which presents the retrieved results in a visually appealing and informative manner. This involved designing the layout, incorporating relevant details such as images, descriptions, and pricing, and ensuring seamless navigation between different listings.
To enhance user experience and facilitate refined searches, I also implemented filtering options. This allows users to customize their search results based on specific criteria, such as location, price range, amenities, and more. By providing filtering functionality, we enable users to narrow down their options and find listings that align with their preferences.
