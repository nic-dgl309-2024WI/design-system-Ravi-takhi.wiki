# Report and project revisions
## Tasks
i. Lunch Tasks<br>
ii. Module 4 presentation<br>
iii. Outback Nursery set up<br>
iv. Outback Nursery code<br>
v. Design System<br>
vi. Testing<br>
### Feedback
In the Module 4 presentation, the instructor provided valuable feedback on several areas that require attention. Firstly, there's a need to avoid using namespaces, as they can clutter the codebase and make it harder to maintain. Additionally, the prefix "on-" used in class names should be reconsidered, as it doesn't adhere to best practices.

Furthermore, the inclusion of "design-system.css" directly in "index.html" is discouraged, as it can lead to tangled dependencies and hinder scalability. The presence of errors in Visual Studio Code (VSC) suggests potential issues in the codebase that need to be addressed for smoother development.

BEM (Block Element Modifier) methodology should be applied correctly, as in the case of "on-align__items--center," where "items" isn't an element of "align." Adjusting it to "l-align-items--center" aligns better with BEM principles.

Moreover, components should be designed to be flexible and reusable across different sections. Therefore, including section names in component naming should be avoided to enhance flexibility and maintainability.

Lastly, it's recommended to place the CSS reset at the top of the "styles.css" file to ensure a consistent baseline for styling across browsers. Implementing these suggestions will contribute to a cleaner, more organized, and maintainable codebase.

### Revisions

I've made several improvements to the website based on the feedback I received. First off, I've assigned namespaces to all the classes used in the code. This helps keep things organized and makes it clearer what each part of the website is responsible for. Additionally, I've adopted a naming convention called BEM (Block Element Modifier) for class names. This makes it easier to understand the relationship between different elements on the page.

Instead of relying on predefined components for designing sections, I've opted to use classes to style them. This approach offers greater flexibility, allowing the design to be easily customized and reused in different parts of the website. Furthermore, I've moved some style settings, such as the CSS reset properties, to the top of the page. This ensures consistency in styling across the entire website.

Another aspect I addressed is the layout of the footer. By adjusting the column width, I've improved the overall appearance and usability of the footer section. Additionally, I've added spacing between paragraphs to enhance readability.

In terms of functionality, I've ensured that the slider in the testimonials section is functioning correctly. This allows users to easily navigate through different testimonials. Finally, I've updated the buttons and links throughout the website to encourage greater interaction and engagement from visitors.

### Reflection

This project taught me a lot. I spent time learning how to make a slider using JavaScript. It was tricky, so I watched YouTube videos and did a lot of research. I also learned how to create an accordion, which was another interesting challenge.

As I worked on the project, I realized how important different parts of a website are for users. Things like menus, sliders, and accordions make a big difference in how easy and enjoyable a website is to use.

Overall, this project helped me become better at web development. I learned new skills and got a better understanding of how to make websites that people love to use.

### Bonus Revisions
In addition to addressing the feedback I received, I focused on improving the layout of the container and spacing pages. These two pages stood out from the rest of the design system, so I worked on them to ensure they matched the style of the other pages. By making these adjustments, I aimed to create a more cohesive and consistent experience across the entire website.

Apart from that, I updated the content strategy page on the wiki to match the final content on the website. Originally, I included elements like a search bar and promotions that were not used in the final homepage. I removed these unnecessary pieces of information to streamline the content and ensure it accurately reflected the website's final design and features.
