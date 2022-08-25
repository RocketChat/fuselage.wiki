The components can be: `Simple` or `Complex` and `Visual` or `Logical`

The components can lives on: `Application` or `Fuselage Library`

The components rules matrix

. | Fuselage Level | Application Level
----------- | ----------- | ------------
Simple & Visual | ✅ | ❌
Complex & Visual | ✅ | ✅
Simple & Logical | ❌ | ❌
Complex & Logical | ❌ | ✅

## Simple Components
This is the lowest level of your component, a unique part of an interface. A good example of this is the `Button` Component

### Variation over styles 
Instead of using style based props names e.g. Blue or Gray, uses names that suggests the variation of your component e.g Primary or Secondary

<img width='300px' src='https://user-images.githubusercontent.com/27704687/186257526-a3bce55a-3eeb-4815-9bf0-569e79528f5f.png' />

### Do not use magic numbers or values

✅ Correct example, passing the `small` and `square` prop that will handle the size of the component 

<img width="354" src="https://user-images.githubusercontent.com/27704687/186256861-1286b963-bccc-468f-b377-6f3e985de569.png" />
<br/ >

❌ Wrong example, using magic numbers to define the size of the component

<img width="354" alt="Screen Shot 2022-08-23 at 17 16 02" src="https://user-images.githubusercontent.com/27704687/186257221-1281351a-17c3-4840-913c-85af64d3c338.png">

### Prefer customization through CSS-vars
It's not appropriate using css random values, do prefer to use customization using CSS-vars

<img width="331" alt="Screen Shot 2022-08-23 at 22 49 53" src="https://user-images.githubusercontent.com/27704687/186299926-d5243acd-7423-4a13-acfe-0f0cf041790b.png">


### Every variation should be exposed and described in Storybook
It's important to expose each variation to allow developers or designers to check the existing possibilities. <br />
Also, it should have a description, if the variation, isn't self-explanatory

<img width="700" alt="Screen Shot 2022-08-23 at 17 31 17" src="https://user-images.githubusercontent.com/27704687/186259765-4ee6e5e1-da1f-439b-aaac-05683714f75f.png">

### Unit tests for the all possible component behaviors
Guarantee that all the planned behaviors be covered by unit tests 

<img width="610" alt="Screen Shot 2022-08-23 at 17 37 36" src="https://user-images.githubusercontent.com/27704687/186260845-4c673c42-e45e-43f8-bf50-1ebf769d7635.png">

### Avoid Box Component
The usage of `Box` is recommended for Simple or Complex Components **mainly** (save the cases when we need to quickly prototype a component) on the Application Level as it's a wildcard component, for simple components, we suggest avoiding it and build the component using HTML tags

## Complex Components 
A mix of simple components results in a complex component

### Only visual, no logic
Handle just the user interface and left it prepared to receive the logic 

<img width='600px' src='https://user-images.githubusercontent.com/27704687/186262142-bb6a3354-d1f4-410d-bde9-6640bd7ccbcd.png' />

### Split the component in a easy to understanding way
<img width="376" alt="Screen Shot 2022-08-23 at 18 08 30" src="https://user-images.githubusercontent.com/27704687/186266040-7a83f7fb-e176-4ee4-a506-55b33f34132e.png">

### Preferred get started using Storybook, allowing to keep the logic away

<img width="630" alt="Screen Shot 2022-08-23 at 18 22 21" src="https://user-images.githubusercontent.com/27704687/186268971-4ea3b170-0987-49c5-8dcd-38732b8e8cc8.png">

### Child Components can't be used outside of the scope
❌ Wrong example on composing components

<img width="563" alt="Screen Shot 2022-08-23 at 18 28 59" src="https://user-images.githubusercontent.com/27704687/186269739-be231316-bbfd-4c59-83f8-35891d856115.png">

✅ Correct example to composing components

<img width="557" alt="Screen Shot 2022-08-23 at 18 29 55" src="https://user-images.githubusercontent.com/27704687/186269892-5f5b5c4a-84e0-4b4d-b31c-0e4a4cc918d8.png">

### HTML elements, Box, and Box props should be encapsulated
❌ Wrong example on composing components

<img width="681" alt="Screen Shot 2022-08-23 at 18 36 30" src="https://user-images.githubusercontent.com/27704687/186270918-d3f5e239-1b97-4c41-b188-250fe55a744c.png">

✅ Correct example to composing components

<img width="780" alt="Screen Shot 2022-08-23 at 18 38 00" src="https://user-images.githubusercontent.com/27704687/186271106-42621cd3-b607-4783-a49d-f046cbbcd2e0.png">


### Offer hooks as helpers
In the example below the `useVideoConfControllers` was provided to control the state of the popup's controllers 
<img width="797" alt="Screen Shot 2022-08-23 at 18 16 31" src="https://user-images.githubusercontent.com/27704687/186267266-d8df1ce2-a3ab-4848-8eaf-73e61a2d112f.png">

<img width="515" alt="Screen Shot 2022-08-23 at 18 19 23" src="https://user-images.githubusercontent.com/27704687/186267730-9d553869-8112-4f8a-8adb-3085580f3311.png">


### Understanding the component and defining the scope (where it's going to live)
Usually, a new component is born based on the needing of the Product Design Team, and its the responsibility of the front-end engineer to verify the real need of this new component. A new component generates a big effort, so it's highly recommended to validate with the product manager and the designers involved the possibility of using Complex Components as an MVP to validate the new idea and the user flow and only after, moving on to creating a new component on Fuselage Level.

> How do I know my component should be part of the Fuselage library?

A good example of this process is the `VerticalBar` component which started as a Complex Component on the Application Level and now we're moving it to the Fuselage Level because more than one application can benefit from the component. E.g Rocket.Chat Application and Cloud Portal


## Logical Components

### Use the child components, to compose a the logical complex component

<img width="619" alt="Screen Shot 2022-08-23 at 23 12 23" src="https://user-images.githubusercontent.com/27704687/186302394-ad47d3ef-2358-4f52-92a4-9ef6fba8e65c.png">

### Hold the logic and state
lorem ipsum indolor

### Customization through the variations

<img width="462" alt="Screen Shot 2022-08-23 at 23 20 42" src="https://user-images.githubusercontent.com/27704687/186303301-8f6a5393-c891-47cc-bebd-40034334b68d.png">
<br />
<img width="668" alt="Screen Shot 2022-08-23 at 23 18 46" src="https://user-images.githubusercontent.com/27704687/186303096-75c8a69b-0815-4e1a-87a8-d90cbfd74035.png">

### Avoid direct styles
<img width="549" alt="Screen Shot 2022-08-23 at 23 27 09" src="https://user-images.githubusercontent.com/27704687/186304105-8109af63-e7ce-415c-aad3-100bc511e947.png">

### Avoid CSS-in-JS
<img width="559" alt="Screen Shot 2022-08-23 at 23 24 28" src="https://user-images.githubusercontent.com/27704687/186303858-7f9d8a59-8eed-4dad-bacd-3b0a1212bffa.png">


### Use the states of the component 
<img width="778" alt="Screen Shot 2022-08-23 at 23 16 08" src="https://user-images.githubusercontent.com/27704687/186302823-587465fc-ddbe-491e-84a1-657efe0e2553.png">

Each state should render the proper Complex Component

<img width="618" alt="Screen Shot 2022-08-23 at 23 40 50" src="https://user-images.githubusercontent.com/27704687/186307204-149b858f-bc66-450f-a68a-7cf257e61520.png">
