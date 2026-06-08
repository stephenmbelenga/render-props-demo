# Render Props & Compound Components

A short guide and examples for the Render Props pattern and the Compound Components pattern.

## Overview

- Render Props: a technique for sharing code between React components using a prop whose value is a function.
- Compound Components: a pattern that groups related components and shares state implicitly via context or parent-child coordination.

## Render Props Pattern

Description

Render props are components that accept a function as a child or prop and call that function to render content, passing internal state and helpers.

When to use

- When you want to give callers full control over rendering while sharing behavior/state.
- Good for small composable APIs and replacing some HOC use-cases.

## Compound Components Pattern

Description

Compound components are a set of components that work together and share state through context or by prop injection from a parent component. They provide a nicer declarative API for consumers.

## Run the demo

```bash
npm install
npm start
```

## Further reading

- "Advanced React Patterns" (Egghead/various talks)
- React docs: Composition vs Inheritance
