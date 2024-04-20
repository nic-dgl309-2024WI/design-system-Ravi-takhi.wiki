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

### 