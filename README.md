/**
 * Deadeye3240 - Code Warrior Profile
 * -----------------------------------
 * Code is my weapon. Logic is my battlefield.
 * I build, break, and rebuild till perfection hits.
 * 
 * Welcome to my code domain.
 */

class Developer {
  constructor({
    name = "Deadeye3240",
    alias = "Code Warrior",
    location = "USA",
    skills = ["JavaScript", "Python", "C++", "System Design", "Problem Solving"],
    motto = "Stay sharp, ship fast, keep it clean.",
    passion = "Turning ideas into flawless execution.",
    goals = [
      "Master every challenge",
      "Innovate fearlessly",
      "Leave a legacy in code"
    ],
    contact = "contact@deadeye3240@gmail"
  } = {}) {
    this.name = name
    this.alias = alias
    this.location = location
    this.skills = skills
    this.motto = motto
    this.passion = passion
    this.goals = goals
    this.contact = contact
  }

  sayHi() {
    console.log(`👋 Yo! ${this.name} here, aka "${this.alias}".`)
    console.log(`📍 Location: ${this.location}`)
    console.log(`💬 Contact: ${this.contact}`)
    console.log(`Let's build something epic together!\n`)
  }

  showSkills() {
    console.log(`🛠️ Skills: ${this.skills.join(", ")}`)
  }

  showMotto() {
    console.log(`💡 Motto: "${this.motto}"`)
  }

  showPassion() {
    console.log(`🔥 Passion: ${this.passion}`)
  }

  showGoals() {
    console.log("🎯 Goals:")
    this.goals.forEach((goal, i) => {
      console.log(`  ${i + 1}. ${goal}`)
    })
  }

  introduce() {
    this.sayHi()
    this.showSkills()
    this.showMotto()
    this.showPassion()
    this.showGoals()
  }
}

// Instantly create and run the profile
new Developer().introduce()
