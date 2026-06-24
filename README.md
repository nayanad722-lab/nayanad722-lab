class NayanaD:
    def __init__(self):
        self.name       = "Nayana D"
        self.role       = "Python Full Stack Developer"
        self.college    = "Government Engineering College, Ramanagara"
        self.degree     = "B.E in Computer Science Engineering"
        self.cgpa       = 8.4
        self.batch      = "2022 – 2026"
        self.location   = "Karnataka, India 🇮🇳"
        self.email      = "nayanad722@gmail.com"
        self.languages  = ["Python", "JavaScript", "SQL"]
        self.frameworks = ["Django", "Flask", "Bootstrap", "Streamlit"]
        self.databases  = ["MySQL", "PostgreSQL", "SQLite"]
        self.tools      = ["Git", "GitHub", "Postman", "VS Code"]
        self.concepts   = ["REST APIs", "MVC", "ORM", "Agile"]

    def career_objective(self):
        return (
            "Build scalable, production-ready full stack "
            "web applications that create real-world impact 🚀"
        )

    def currently(self):
        return {
            "learning"  : "Advanced Django REST Framework & PostgreSQL",
            "building"  : "AI-powered web applications",
            "open_to"   : "Python Full Stack Developer roles",
            "fun_fact"  : "I improved search relevance by ~40% with NLP! 🧠"
        }

me = NayanaD()
print(me.career_objective())
