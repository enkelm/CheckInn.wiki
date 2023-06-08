# Week 1
________________________________________
In the first week, our group brainstormed and came up with the general idea for our project, which is to develop a Hotel Management System similar to AirBnb. We aimed to create a platform where users can book hotels or homes in different regions based on their preferences. We also discussed how managers and administrators can track customer information, earnings, and provide services to enhance the establishment's rating. Our main objective is to make the system user-friendly, ensuring a functional and secure booking and payment process. Additionally, we want to offer owners a feature-rich platform to showcase their accommodations and attract customers.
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
Over the course of this week, I dedicated my efforts to advancing my assigned task, which primarily involved developing various functions and procedures that play a crucial role in facilitating the reservation process within the system. One aspect I focused on was database management, where I worked on designing efficient schemas, implementing data models, and ensuring seamless handling and storage of reservation-related information.

# Week 8
________________________________________
To effectively tackle the task of generating sequence diagrams, Sara and I worked together as a team. We divided the workload and took joint responsibility for creating these diagrams. Our collaboration involved closely analyzing the activity diagrams previously created by Dario and Armend, which provided us with valuable insights into the system's workflow and interactions. By leveraging their activity diagrams as a reference, we were able to identify the key processes and interactions that needed to be represented in the sequence diagrams. Through our collaborative efforts, we ensured a comprehensive and accurate depiction of the system's behavior and communication flow.

# Week 9
________________________________________
After receiving feedback, Sara and I recognized the importance of further analyzing additional scenarios and cases that would enhance the effectiveness of our project. We actively collaborated with Dario and Armend, working closely together to ensure the production of comprehensive and accurate sequence diagrams. By leveraging their expertise and insights, we were able to incorporate a wide range of relevant interactions and behaviors into the diagrams. This collaborative effort enabled us to refine and finalize the sequence diagrams, ensuring that they accurately captured the system's functionality and communication flow. Through our collective collaboration, we successfully created a set of sequence diagrams that will serve as valuable references for the project's development and implementation.

# Week 10
________________________________________
I continued my work on the backend together with Sara, specifically focusing on enhancing the ReservationService. One of the key features I worked on was implementing a cancellation functionality that allows users to cancel their reservations. This involved developing the necessary logic and endpoints to handle user-initiated cancellations, ensuring that the cancellation process is smooth and properly updates the system's records.
Additionally, I dedicated time to implementing an automatic reservation cancellation mechanism. This feature automatically cancels reservations once their end date has passed, freeing up the accommodation or room for other potential bookings.
To implement the automatic reservation cancellation mechanism, we conducted research on Hangfire. Hangfire is a widely-used library that facilitates background job processing in .NET applications. It provides a simple and efficient way to schedule recurring tasks and perform background processing, making it well-suited for automating the cancellation of reservations based on their end dates.
By leveraging Hangfire, we were able to set up a background job that periodically checks the end dates of reservations and automatically cancels them once they have expired. This eliminates the need for manual intervention and ensures that the system efficiently manages reservation availability