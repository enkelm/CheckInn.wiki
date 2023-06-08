# Week 1
________________________________________
In the first week, our main focus was on deciding the direction of the project. We shared and discussed various ideas, initially considering the development of a Software-as-a-Service (SaaS) application for managing hotels and complexes. However, after careful consideration, we reached a consensus to create a platform that resembled Airbnb, but with a specific focus on listing hotels and rentals. We also briefly discussed the approach we would take to move forward with the project.
# Week 2
________________________________________
During the second week of our project, our group made progress in defining the project's requirements and discussing the user roles. We identified three main user roles: administrators, managers, and users. The administrator role would be responsible for website management, while managers would handle their own businesses within the system. Users, on the other hand, would have the ability to search for and book accommodations based on their preferences. Additionally, we identified the entities that our software would need, such as properties, guests, and bookings. My specific contribution during this week was working with the team to identify the attributes associated with each entity, such as location, size, amenities, and guest information.
# Week 3
________________________________________
Moving on to the third week, our focus shifted towards clarifying the project goals and user roles. We aimed to define the purpose of the booking website, which was to provide a platform for property owners to list their properties and for guests to search and book accommodations. I played a role in this process by helping to identify the different types of users that the website would serve and their specific roles and responsibilities. This involved understanding the needs and expectations of property owners, guests, and administrators within the system. Additionally, I collaborated with Dario to identify the functional requirements for our booking website, which included features such as a search function for guests, a booking system, and a management system for property owners to handle their listings, payment history, property checking, and ratings.
# Week 4
________________________________________
In the fourth week, my focus was on studying and familiarizing myself with .NET, which was a new framework for me. With the guidance of Enkel, who had experience in this field, I delved into the coding environment, models, DTOs (Data Transfer Objects), and controllers within .NET. Although I faced some challenges, I was determined to adapt and overcome the learning curve. This week was crucial in preparing ourselves for the development phase, as we recognized that understanding the technology stack was essential for implementing the logic and functionality of the program.

# Week 5
________________________________________
In the fifth week, we continued to deepen our understanding of .NET and its components. I worked closely with the backend team to set up the initial project and focus on creating the necessary entities, repositories, and services. These components formed the backbone of our application's business logic. By establishing this backend architecture, we laid the foundation for the system's functionality and paved the way for further development in the subsequent weeks.
# Week 6
________________________________________
MIDTERM WEEK

# Week 7
________________________________________
Throughout this week, my main focus was on making progress with my assigned task, which involved developing different functions and procedures essential for streamlining the reservation process within the system. A significant aspect of my work involved database management, where I dedicated my efforts to designing efficient schemas and implementing data models. My goal was to ensure smooth handling and storage of all reservation-related information, optimizing the system's performance in this crucial area.
# Week 8
________________________________________
In order to successfully tackle the task of creating sequence diagrams, Sara and I formed a collaborative team. We worked together, dividing the workload and sharing responsibility for generating these diagrams. Our teamwork involved a thorough analysis of the activity diagrams previously prepared by Dario and Armend, which offered valuable insights into the workflow and interactions within the system. By using their activity diagrams as a guide, we were able to identify the crucial processes and interactions that needed to be depicted in the sequence diagrams. Through our joint efforts, we achieved a comprehensive and precise representation of the system's behavior and communication flow.

# Week 9
________________________________________
After receiving feedback, Elisa and I acknowledged the significance of conducting further analysis on additional scenarios and cases to enhance the effectiveness of our project. We actively collaborated with Dario and Armend, working closely as a team to ensure the creation of comprehensive and precise sequence diagrams. By capitalizing on their expertise and insights, we were able to integrate a wide range of relevant interactions and behaviors into the diagrams. This collaborative endeavor allowed us to refine and finalize the sequence diagrams, ensuring their accurate depiction of the system's functionality and communication flow. Through our collective collaboration, we successfully produced a set of sequence diagrams that will serve as valuable references for the project's development and implementation.

# Week 10
________________________________________
Together with Elisa, I continued my work on the backend, with a specific focus on enhancing the ReservationService. A key aspect of my work involved implementing a cancellation functionality that allows users to cancel their reservations. This required the development of the necessary logic and endpoints to handle user-initiated cancellations, ensuring a smooth process that appropriately updates the system's records.
Furthermore, I devoted time to implementing an automatic reservation cancellation mechanism. This feature automatically cancels reservations once their end date has passed, freeing up the accommodation or room for potential new bookings.
To implement the automatic reservation cancellation mechanism, Elisa and I conducted research on Hangfire. Hangfire is a widely-used library in .NET applications that facilitates background job processing. It offers a straightforward and efficient way to schedule recurring tasks and perform background processing, making it an ideal choice for automating reservation cancellations based on their end dates.
By utilizing Hangfire, we successfully set up a background job that periodically checks the end dates of reservations and automatically cancels them once they have expired. This eliminates the need for manual intervention and ensures that the system effectively manages reservation availability.