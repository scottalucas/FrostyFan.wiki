The app features a rotating graphic of fan blades that give the user an at-a-glace picture of the fan's current speed. I wanted that animation to feature two characteristics to provide some polish to the experience. First, the rotational speed needed to change based on the fan's current speed, and the transition between speeds needed to happen smoothly, without jumps or other distractions. Second, changes needed to have some inertia, much like the inertia associated with any heavy equipment.

Available SwiftUI rotation animation solutions are problematic. As it turns out, changing a continuous animation is hard. It's hard to kill previous animations (if you know how to do this I'd love to know), and if you add new animations they will build on top of each other, creating strange effects. It's also hard to make a transition smoothly. It's easy to spin an object by repeatedly rotating it around a degree of symmetry at a given rate. But if you want to change the rate, you need to time the change for the end of an animation cycle. But SwiftUI doesn't have any way to, for example, run a closure when an animation completes, so timing becomes an issue.

The app solves this by using a TimelineView with a continuous Scheduler (.animation). This gives you a rapid-fire cadence of events coupled with a Date property that can be used to calculate an animation frame. It also makes changes easy. Here's the core code. Note the calculations for rotational angles are all in another function (getDeg) focused on the math:

    struct Rotator<Content: View>: View { //this is called in the view. RPM does not need to trigger state redraws since the TimelineView updates continuously. In fact, using a State variable has unintended side effects if/when it triggers a rebuild (i.e. child view properties being reinitialized and causing animation stutters).
        @State var pauseRotation = false
        var rpm: Double
        var content: Content
    
        var body: some View {
            VStack {
                TimelineView(.animation(paused: pauseRotation)) { timeline in
                    RotatedView(rpm: rpm, pacer: timeline.date, pause: $pauseRotation) {
                    content
                    }
                }
            }
        }
    
        init (rpm: Double, content: () -> Content) {
            self.rpm = rpm
            self.content = content ()
        }
    }

    fileprivate struct RotatedView<Content: View>: View { //this struct rotates the underlying View.
        @StateObject var viewModel = RotatingViewModel ()
        @Binding var pauseRotation: Bool
        private var content: Content
        private var pacer: Date
        private var rpm: Double

        var body: some View {
            content
                .rotationEffect(viewModel.getDeg(for: pacer))
                .onChange(of: rpm, perform: { newValue in
                viewModel.setRpm(to: newValue)
                })
                .onReceive(viewModel.pauseRotation) { pause in
                pauseRotation = pause
                }
        }
    
        init (rpm: Double, pacer: Date, pause: Binding<Bool>, _ content: () -> Content) {
            self.content = content ()
            self.pacer = pacer
            self.rpm = rpm
            _pauseRotation = pause
        }
    }

It looks like this at the call site:

    RotatorRender ( rpm: viewModel.displayedRPM ) {
        IdentifiableImage.fanIcon.image
            .resizable ( )
            .aspectRatio ( 1.0, contentMode: .fit )
            .scaleEffect ( 1.75 )
            .blur ( radius: 30 )
            .foregroundColor ( viewModel.houseTempAlarm ? .alarm : .main )
            .ignoresSafeArea ( )
    }

    struct RotatorRender<Content: View>: View { //builds the fan image and rotates it.
        var rpm: Double
        var content: Content
    
        var body: some View {
            Rotator(rpm: rpm) { content }
        }
    
        init (rpm: Double, content: @escaping () -> Content) {
            self.rpm = rpm
            self.content = content ()
        }
    }

The getDeg algorithm is also responsible for adding the "shudder" as the fan comes to zero speed.