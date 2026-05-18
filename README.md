# GutEase AI — Your Gut, Understood

GutEase AI is an intelligent digestive health companion powered by Gemma 4.  
It combines wearable hardware with AI-driven symptom analysis, meal scanning, and personalized therapy recommendations to deliver real-time digestive relief.

Built for athletes, students, women dealing with menstrual digestive flares, and anyone experiencing bloating, cramps, constipation, or IBS-related discomfort.

# The Problem

Digestive distress affects millions of people every day.

- Athletes drop out of races due to GI issues.
- Students sit through lectures in pain.
- Workers skip events and productivity suffers.
- Existing solutions are fragmented, uncomfortable, or inaccessible.

Current options include:
- Medications with dependency risks
- Non-portable heating pads
- Expensive clinical TENS systems
- Generic health chatbots without personalization

GutEase AI was designed to solve this with a wearable-first, AI-powered approach.

# What is GutEase?

GutEase is a wearable belt and patch system that combines:

- Heat Therapy
- Vibration Therapy
- TENS Stimulation

into a single discreet wearable device.

GutEase AI transforms this hardware into an intelligent health system using Gemma 4.


# Core Features

## AI Symptom Checker

Users describe symptoms through text or voice.

Gemma 4:
- Understands symptoms
- Performs safety triage
- Selects the correct therapy mode
- Activates the device automatically


## Meal Scanner

Users photograph meals before or after eating.

Gemma 4:
- Identifies foods
- Predicts digestive risk
- Detects potential triggers
- Recommends preventive therapy modes


## Chat Assistant

A conversational digestive health assistant grounded in clinical research using RAG (Retrieval-Augmented Generation).

Provides:
- Gut health education
- Personalized recommendations
- Research-backed responses
- Multilingual support


## Daily Gut Health Score

GutEase AI generates a personalized daily gut health score from 1–10 based on:
- Symptoms
- Meals
- Sessions
- Therapy effectiveness
- User history


# GutEase Modes

## Cramp Care
Heat + High Frequency TENS

Designed for:
- Abdominal cramps
- Sudden pain
- Menstrual discomfort

Mechanism:
- Heat relaxes muscles
- TENS blocks pain signals using gate control theory


## Bloating Relief
Vibration + Heat

Designed for:
- Gas
- Bloating
- Post-meal discomfort

Mechanism:
- Vibration stimulates peristalsis
- Heat supports parasympathetic digestion


## After Meal
Gentle Vibration + Low Heat

Designed for:
- Daily digestive support
- Preventive care
- Smooth digestion routines

## Cola Rizz
Proprietary Pulsed Vibration + Heat

Designed to recreate the physical sensation of carbonation to stimulate the gastrocolic reflex without consuming fizzy drinks.


# How Gemma 4 Powers GutEase AI

## Native Function Calling

Gemma 4 directly controls wearable hardware through structured function calls.

Example:

```json
{
  "mode": "Cramp Care",
  "modalities": ["heat", "TENS"],
  "heat_level": "42C",
  "tens_frequency": "high",
  "duration": "15 minutes"
}