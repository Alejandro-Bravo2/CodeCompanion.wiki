### References and Inspiration

The idea for this project was born after reading the book **Clean Code**, which outlined numerous common mistakes programmers make, especially when it came to code documentation. I was struck by how a lack of clarity and poor documentation practices can lead to misunderstandings and difficulties when maintaining or expanding a project. This was the starting point for developing a tool to help programmers document their code more effectively.

Initially, I also considered having the program suggest more descriptive names for variables. However, I decided not to include this feature, as the choice of names often depends on the style and conventions of each development team.

As I progressed with the design, I thought that, in addition to improving the documentation, it would be useful to offer a way to organize programming work. Therefore, I incorporated an issue management section in table format, where tasks, their status, and a brief description can be recorded. This feature aims to facilitate organization and tracking of development within the code itself.

Finally, I wanted to address another common problem: the loss of information after long work sessions. To prevent users from losing the progress of their issues and tasks, I decided to implement a system that allows this information to be saved in a file, ensuring that important data is preserved and can be retrieved at any time.


---

## Local or Cloud?

At the beginning of developing this project, I considered whether it should run locally or in the cloud. Both options have advantages and disadvantages that are important to consider.

The local option offers greater compatibility, as the program can run without an internet connection. Additionally, by saving all the information in a JSON file, it's very easy to copy and transfer data between devices: just copy and paste the file. This simplicity and autonomy mean that information management and backup are solely up to the user, without intermediaries or external services.

On the other hand, the cloud option has the appeal of allowing real-time synchronization of changes made from different locations or devices. However, this means that the program depends on third-party services, such as Google or Apple (iCloud), which can pose privacy issues, additional costs, and the need to manage external integrations.

Considering these factors, I opted for an on-premises solution, prioritizing independence and ease of use for the user. However, I don't rule out incorporating cloud functionality in the future, for those who prefer the convenience of automatic syncing and access from anywhere.
