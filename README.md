# responcive-loding-paqge
const Index = () => {
  return (
    <div className="min-h-[300vh]">
      {/* Hero */}
      <section className="relative flex min-h-screen items-center justify-center overflow-hidden bg-nav">
        <div className="absolute inset-0 bg-[radial-gradient(ellipse_at_top,hsl(160_84%_39%/0.08),transparent_60%)]" />
        <div className="relative z-10 text-center px-6 max-w-3xl mx-auto">
          <p className="text-nav-accent font-display text-sm font-semibold tracking-widest uppercase mb-4">
            Welcome
          </p>
          <h1 className="font-display text-5xl md:text-7xl font-bold text-nav-active leading-tight mb-6">
            Scroll down to see the{" "}
            <span className="text-nav-accent">nav change</span>
          </h1>
          <p className="text-nav-foreground text-lg md:text-xl max-w-xl mx-auto mb-10">
            The navigation bar transforms as you scroll — gaining a frosted glass
            effect, shadow, and compact sizing. Hover over menu items to see animated underlines.
          </p>
          <div className="flex items-center justify-center gap-4">
            <a
              href="#features"
              className="inline-flex items-center gap-2 rounded-full bg-nav-accent px-7 py-3 text-sm font-semibold text-nav shadow-lg shadow-nav-accent/25 transition-all hover:shadow-xl hover:shadow-nav-accent/30 hover:scale-105"
            >
              Explore ↓
            </a>
          </div>
        </div>
      </section>

      {/* Features Section */}
      <section id="features" className="py-24 px-6 bg-background">
        <div className="container mx-auto max-w-5xl">
          <h2 className="font-display text-3xl md:text-4xl font-bold text-foreground text-center mb-4">
            Interactive Features
          </h2>
          <p className="text-muted-foreground text-center mb-16 max-w-lg mx-auto">
            Scroll back up and notice the navigation bar smoothly transitions between states.
          </p>
          <div className="grid md:grid-cols-3 gap-8">
            {[
              { title: "Scroll Detection", desc: "Background changes from solid to frosted glass with a subtle border on scroll." },
              { title: "Hover Animations", desc: "Each menu item reveals an animated underline accent on hover." },
              { title: "Active States", desc: "The current page link is highlighted with the accent color." },
            ].map((f) => (
              <div
                key={f.title}
                className="rounded-xl border border-border bg-card p-8 transition-all hover:shadow-lg hover:shadow-primary/5 hover:-translate-y-1"
              >
                <div className="w-10 h-10 rounded-lg bg-primary/10 flex items-center justify-center mb-5">
                  <div className="w-3 h-3 rounded-full bg-primary" />
                </div>
                <h3 className="font-display text-lg font-semibold text-card-foreground mb-2">
                  {f.title}
                </h3>
                <p className="text-muted-foreground text-sm leading-relaxed">
                  {f.desc}
                </p>
              </div>
            ))}
          </div>
        </div>
      </section>

      {/* Spacer section */}
      <section className="py-32 px-6 bg-secondary/50">
        <div className="container mx-auto max-w-2xl text-center">
          <h2 className="font-display text-2xl font-bold text-foreground mb-4">
            Keep scrolling
          </h2>
          <p className="text-muted-foreground">
            The nav stays fixed and responsive throughout the page.
          </p>
        </div>
      </section>
    </div>
  );
};

export default Index;
