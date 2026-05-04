export default function PortfolioWebsite() {
  return (
    <div className="min-h-screen bg-gray-100 text-gray-900 font-sans">
      {/* Hero Section */}
      <section className="bg-gradient-to-r from-blue-900 to-indigo-800 text-white py-20 px-6">
        <div className="max-w-6xl mx-auto text-center">
          <h1 className="text-5xl font-bold mb-4">Anika Tabassum</h1>
          <p className="text-xl mb-6">
            Software Engineering Graduate | Python | Java | SQL | Cloud Technologies
          </p>
          <div className="flex justify-center gap-4 flex-wrap">
            <a
              href="mailto:anika635t@gmail.com"
              className="bg-white text-blue-900 px-6 py-3 rounded-2xl font-semibold shadow hover:scale-105 transition"
            >
              Contact Me
            </a>
            <a
              href="https://www.linkedin.com/in/anika-tabassum-959a5a270"
              target="_blank"
              className="border border-white px-6 py-3 rounded-2xl font-semibold hover:bg-white hover:text-blue-900 transition"
            >
              LinkedIn
            </a>
          </div>
        </div>
      </section>

      {/* About Section */}
      <section className="py-16 px-6">
        <div className="max-w-5xl mx-auto bg-white rounded-3xl shadow-lg p-10">
          <h2 className="text-3xl font-bold mb-6">About Me</h2>
          <p className="text-lg leading-8 text-gray-700">
            I am a Software Engineering graduate from the University of Wollongong with a strong foundation in software development, databases, cloud technologies, and problem-solving. I have hands-on experience working with Python, Java, SQL, MySQL, and software testing frameworks. I enjoy building efficient solutions, collaborating in teams, and continuously learning new technologies.
          </p>
        </div>
      </section>

      {/* Skills Section */}
      <section className="py-16 px-6 bg-white">
        <div className="max-w-6xl mx-auto">
          <h2 className="text-3xl font-bold mb-10 text-center">Technical Skills</h2>

          <div className="grid md:grid-cols-3 gap-6">
            <div className="bg-gray-100 p-6 rounded-2xl shadow">
              <h3 className="text-xl font-semibold mb-4">Programming</h3>
              <ul className="space-y-2 text-gray-700">
                <li>Python</li>
                <li>Java</li>
                <li>SQL</li>
                <li>MySQL</li>
              </ul>
            </div>

            <div className="bg-gray-100 p-6 rounded-2xl shadow">
              <h3 className="text-xl font-semibold mb-4">Cloud & Tools</h3>
              <ul className="space-y-2 text-gray-700">
                <li>AWS (Basics)</li>
                <li>Microsoft Azure</li>
                <li>Google Cloud Platform</li>
                <li>GitHub</li>
              </ul>
            </div>

            <div className="bg-gray-100 p-6 rounded-2xl shadow">
              <h3 className="text-xl font-semibold mb-4">Testing & Security</h3>
              <ul className="space-y-2 text-gray-700">
                <li>JUnit</li>
                <li>PyTest</li>
                <li>Cybersecurity Awareness</li>
                <li>Data Privacy Principles</li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      {/* Projects Section */}
      <section className="py-16 px-6">
        <div className="max-w-6xl mx-auto">
          <h2 className="text-3xl font-bold mb-10 text-center">Projects</h2>

          <div className="grid md:grid-cols-2 gap-8">
            <div className="bg-white p-8 rounded-3xl shadow-lg hover:shadow-2xl transition">
              <h3 className="text-2xl font-semibold mb-4">Capstone Project</h3>
              <p className="text-gray-700 leading-7 mb-4">
                Group project completed at the University of Wollongong. Achieved Distinction and contributed to data analysis, software development, and project collaboration.
              </p>
              <div className="flex flex-wrap gap-2">
                <span className="bg-blue-100 text-blue-800 px-3 py-1 rounded-full text-sm">Python</span>
                <span className="bg-blue-100 text-blue-800 px-3 py-1 rounded-full text-sm">Java</span>
                <span className="bg-blue-100 text-blue-800 px-3 py-1 rounded-full text-sm">Data Analysis</span>
              </div>
            </div>

            <div className="bg-white p-8 rounded-3xl shadow-lg hover:shadow-2xl transition">
              <h3 className="text-2xl font-semibold mb-4">Database Management Project</h3>
              <p className="text-gray-700 leading-7 mb-4">
                Designed and implemented SQL and MySQL database systems for academic coursework with efficient data handling and optimisation.
              </p>
              <div className="flex flex-wrap gap-2">
                <span className="bg-green-100 text-green-800 px-3 py-1 rounded-full text-sm">SQL</span>
                <span className="bg-green-100 text-green-800 px-3 py-1 rounded-full text-sm">MySQL</span>
                <span className="bg-green-100 text-green-800 px-3 py-1 rounded-full text-sm">Database Design</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      {/* Experience Section */}
      <section className="py-16 px-6 bg-white">
        <div className="max-w-5xl mx-auto">
          <h2 className="text-3xl font-bold mb-10 text-center">Professional Experience</h2>

          <div className="space-y-8">
            <div className="bg-gray-100 p-8 rounded-3xl shadow">
              <h3 className="text-2xl font-semibold">Online Customer Order Processor – Woolworths</h3>
              <ul className="mt-4 space-y-2 text-gray-700 list-disc list-inside">
                <li>Processed 30+ online customer orders per shift accurately and efficiently.</li>
                <li>Maintained food safety and quality standards.</li>
                <li>Collaborated with team members to meet daily targets.</li>
                <li>Resolved customer issues and ensured customer satisfaction.</li>
              </ul>
            </div>

            <div className="bg-gray-100 p-8 rounded-3xl shadow">
              <h3 className="text-2xl font-semibold">Sales Consultant – Innox Retail Shop</h3>
              <ul className="mt-4 space-y-2 text-gray-700 list-disc list-inside">
                <li>Assisted customers with product recommendations.</li>
                <li>Improved customer satisfaction through communication and service.</li>
                <li>Supported daily sales operations and store activities.</li>
              </ul>
            </div>
          </div>
        </div>
      </section>

      {/* Education Section */}
      <section className="py-16 px-6">
        <div className="max-w-5xl mx-auto bg-white rounded-3xl shadow-lg p-10">
          <h2 className="text-3xl font-bold mb-6">Education</h2>

          <div>
            <h3 className="text-2xl font-semibold">Master of Computer Science (Software Engineering)</h3>
            <p className="text-gray-700 mt-2">University of Wollongong | 2023 – 2025</p>
            <p className="text-gray-700 mt-4 leading-7">
              Relevant Coursework: Software Engineering, Database Systems, Web Development, Cloud Computing, and Data Structures & Algorithms.
            </p>
          </div>
        </div>
      </section>

      {/* Contact Section */}
      <section className="bg-blue-900 text-white py-16 px-6">
        <div className="max-w-4xl mx-auto text-center">
          <h2 className="text-3xl font-bold mb-6">Contact</h2>

          <div className="space-y-3 text-lg">
            <p>Email: anika635t@gmail.com</p>
            <p>Phone: 0449 226 104</p>
            <p>Location: Campbelltown, NSW</p>
            <p>
              LinkedIn: 
              <a
                href="https://www.linkedin.com/in/anika-tabassum-959a5a270"
                target="_blank"
                className="underline ml-1"
              >
                View Profile
              </a>
            </p>
          </div>
        </div>
      </section>
    </div>
  );
}
