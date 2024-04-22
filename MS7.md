This week's purpose was to learn about architecture, programming designs and patterns and architecture for apps.

# Value Proposition

UniFood revolutionizes the campus dining experience with its all-in-one app, providing a seamless and diverse culinary adventure for students. With an extensive array of dining options, from local favorites to global cuisines, UniFood ensures that everyone finds its perfect match without leaving campus. What sets us apart is our commitment to personalization – leveraging advanced technology, we offer tailored food recommendations based on individual preferences, dietary needs, and past choices. Beyond mere convenience, UniFood becomes a community builder, facilitating shared experiences through features like shared reviews, food discovery challenges, and group ordering. Our app saves students precious time with a user-friendly interface, quick ordering, and efficient delivery. To sweeten the deal, UniFood introduces an enticing loyalty program, rewarding users with exclusive perks and discounts. Seamlessly integrated into the campus ecosystem, UniFood transforms every meal into a communal and rewarding experience, where students can share, discover, and savor the best of local culinary delights together.

## How do the smart features help me to generate value?

UniFood's smart features are designed to enhance the overall dining experience for students, providing not just convenience but also a personalized and communal aspect to their meals. Here's how the smart features generate value:

- **Personalized Recommendations**: The technology used by UniFood analyzes individual preferences, dietary needs, and past choices. This ensures that each user receives tailored food recommendations, saving them time and ensuring they discover new dishes that align with their tastes.

- **Community Building**: UniFood goes beyond being just a food app; it becomes a community builder. Shared reviews, food discovery , and more features to encourage social interactions and shared experiences among students. This not only creates a sense of community but also adds a fun and social aspect to the dining experience.

## How the CAS features help me to generate value?

Location-based features in a context-aware system provide valuable information about a user's geographical position

- UniFood seamlessly transitions between campus locations, adjusting the available restaurants and menus based on the user's current campus or designated location.

# UX/UI Aspects

## Color Palette

For the UniFood app we are using earthy-like colors, in a sense that allows users to feel confident in the UI and is easy to navigate due to the correct placement and use of colors.

![image](https://github.com/ISIS3510-202401-Team31/Wiki/assets/78369609/a83cfce1-5053-4e0f-aa80-7d83948c6d41)

## Fonts

In our application, we've carefully selected a total of four fonts to elevate the visual appeal and convey a cohesive design language. Two of these fonts take center stage, specifically used for titles and supplementary banners associated with headings. The remaining two fonts are thoughtfully chosen for the overall text throughout the app, each assigned based on functionality and placement. This strategic font selection enhances readability and user experience, contributing to a harmonious and aesthetically pleasing interface.

| UniFood example | Font name |
| ------------- | ------------- |
| ![image](https://github.com/ISIS3510-202401-Team31/Wiki/assets/78369609/052b8d04-b036-4d42-85c4-293953bdf5d3)  | ![image](https://github.com/ISIS3510-202401-Team31/Wiki/assets/78369609/e05ece0d-bd9f-4436-97fa-30f33d0c59bd) |
| ![image](https://github.com/ISIS3510-202401-Team31/Wiki/assets/78369609/fcfc8a1e-3f1b-45af-95d1-4977fc01b580)  | ![image](https://github.com/ISIS3510-202401-Team31/Wiki/assets/78369609/fd34b422-6e27-4352-8283-63b417c58934) |
| ![image](https://github.com/ISIS3510-202401-Team31/Wiki/assets/78369609/c9b014e2-6354-41e0-8c1c-1419e80e0d1e)  |  ![image](https://github.com/ISIS3510-202401-Team31/Wiki/assets/78369609/74b98191-946e-4e76-9e5f-a9809f926b63) |
| ![image](https://github.com/ISIS3510-202401-Team31/Wiki/assets/78369609/cbbce4ec-d93f-4c42-85ec-04fc23b9dca0)  | ![image](https://github.com/ISIS3510-202401-Team31/Wiki/assets/78369609/0fabe45a-8470-476c-bdff-5088517ae360) |

## Icons

For the Figma prototype we used icons from Flat Icon page, for the implementation and native prototypes we could try to use the same image icons or use the default Icon library from the different frameworks

![image](https://github.com/ISIS3510-202401-Team31/Wiki/assets/78369609/28dca22d-4f81-42f2-982c-5bed6e7336cc)

## Images and Illustrations

Due to the app's purpose and intend within the community, the images used in the app won't be from an specific library or somethin related, they will be directly from the restaurant's info, but they will have different presentations, like circled avatars, banners and inside cards.

![image](https://github.com/ISIS3510-202401-Team31/Wiki/assets/78369609/67a433d6-f0e8-40f1-b14b-3d9369e09e72)

## Navigational Patterns

Regarding Navigational Patterns we have an infinite scroll on the restaurants display to show all the existing restaurants without any limit, additionally there are a few buttons that help the user access his profile or return to the previous page but we didn't see necessary a navigation bar because of the features we will be implementing. In the profile view there is a list of options that allow the user to select to which page related directly to the user, like points or preferences.

![image](https://github.com/ISIS3510-202401-Team31/Wiki/assets/78369609/a581bd9d-c2ce-492b-bea4-f64b3e26bfac)
![image](https://github.com/ISIS3510-202401-Team31/Wiki/assets/78369609/b71b3e61-601e-4d21-a20a-2522f2fdeef4)
![image](https://github.com/ISIS3510-202401-Team31/Wiki/assets/78369609/2c3a9a5a-2d34-426d-92e0-f59f0da5140e)

# Implemented Views

## Flutter (Mariana, David, Nicolás)

| Figma view| Implemented view |
| ------------- | ------------- |
| ![figma view](https://github.com/ISIS3510-202401-Team31/Wiki/assets/78225654/c578c339-025d-4e65-be4f-695b1eb7e772) | ![implemented view](https://github.com/ISIS3510-202401-Team31/Wiki/assets/78225654/69c2c9ec-1832-441e-a407-7eb9754d1e1e) |
| ![image](https://github.com/ISIS3510-202401-Team31/Wiki/assets/78225654/024b7e85-570b-4b14-8372-625029900442)  |![image](https://github.com/ISIS3510-202401-Team31/Wiki/assets/78225654/6704d13a-aedd-4e1d-b551-ec1a37eff51d) |
| ![image](https://github.com/ISIS3510-202401-Team31/Wiki/assets/78225654/cbcec8d1-ab55-4d86-9d29-f79a8b7aae56)  | ![image](https://github.com/ISIS3510-202401-Team31/Wiki/assets/78225654/69fd4caf-2910-4870-9a02-89021f62ee77) |
| ![image](https://github.com/ISIS3510-202401-Team31/Wiki/assets/78225654/8092e80a-2f33-4b41-968d-aff4864caa49) | ![image](https://github.com/ISIS3510-202401-Team31/Wiki/assets/78225654/be124c22-0383-494c-b26c-0b4c3c16dfce) |
| ![image](https://github.com/ISIS3510-202401-Team31/Wiki/assets/78225654/7e36c7bd-4c85-4b39-ace4-bfa4012f30ec) | ![image](https://github.com/ISIS3510-202401-Team31/Wiki/assets/78225654/b689c6f8-3eaf-475e-b10c-55b82e8bc610)| 
|![image](https://github.com/ISIS3510-202401-Team31/Wiki/assets/78225654/487b901d-e894-4ca8-b04f-67e475fe1b20) | ![image](https://github.com/ISIS3510-202401-Team31/Wiki/assets/78225654/0dda5f8c-c3c6-4df8-ad54-3edb01742630)|
| ![image](https://github.com/ISIS3510-202401-Team31/Wiki/assets/78225654/6a28a16d-71cd-4a59-b2ba-829061b1b155) | ![image](https://github.com/ISIS3510-202401-Team31/Wiki/assets/78225654/e10dc58c-2d43-4d49-b4c9-b4a45d361992)|


## Kotlin (Daniel, Carlos, Jesús)
  
| Figma view| Implemented view |
| ------------- | ------------- |
| ![figma view](https://github.com/ISIS3510-202401-Team31/Wiki/assets/78225654/c578c339-025d-4e65-be4f-695b1eb7e772) | ![implemented view](https://github.com/ISIS3510-202401-Team31/Wiki/blob/main/Files/Inicio_Unifood.png) |
| ![image](https://github.com/ISIS3510-202401-Team31/Wiki/assets/78225654/024b7e85-570b-4b14-8372-625029900442) | ![image](https://github.com/ISIS3510-202401-Team31/Wiki/blob/main/Files/login_Unifood.png) |
| ![image](https://github.com/ISIS3510-202401-Team31/Wiki/assets/78225654/cbcec8d1-ab55-4d86-9d29-f79a8b7aae56) | ![image](https://github.com/ISIS3510-202401-Team31/Wiki/blob/main/Files/signUp_Unifood.png)|
|<img width="284" alt="profileUserFigma" src="https://github.com/ISIS3510-202401-Team31/Wiki/assets/98607003/74fdd35b-6465-48f4-ba05-0f98e78f8a6e">|<img width="297" alt="Profileview" src="https://github.com/ISIS3510-202401-Team31/Wiki/assets/98607003/eb2ff2ae-2c38-4a4a-a612-a47e370ae8ab">|
|<img width="286" alt="RestaurantViewFigma" src="https://github.com/ISIS3510-202401-Team31/Wiki/assets/98607003/064e51be-1f0a-4ce7-98b3-507f6617509c">|<img width="247" alt="RestauranView" src="https://github.com/ISIS3510-202401-Team31/Wiki/assets/98607003/600e389a-69f8-4170-8fef-6b821c724505">|
|![image](https://github.com/ISIS3510-202401-Team31/Wiki/assets/78225654/7e36c7bd-4c85-4b39-ace4-bfa4012f30ec) | ![image](https://github.com/ISIS3510-202401-Team31/Wiki/assets/69691593/a50bd251-bae5-49bb-ab96-0ac7f3303f43)|
|![Map Friends](https://github.com/ISIS3510-202401-Team31/Wiki/assets/69691593/fdc45ce0-b5fe-4577-9e8b-c056f1126cc4) | ![Screenshot 2024-03-09 030143](https://github.com/ISIS3510-202401-Team31/Wiki/assets/69691593/98748387-e24d-474a-8815-1febba9b5222) |