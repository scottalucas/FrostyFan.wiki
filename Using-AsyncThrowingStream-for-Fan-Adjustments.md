Using the fan's API presents a number of challenges that make adjusting speed and the timer difficult. The API supports 4 commands: speed up, speed down, off, and add an hour to the timer. The API responds to each command with fan status. You can query the fan without a command and receive status information without making any operational changes. In the app, that's called a "refresh" request.

Adjustments to speed and the timer are best thought of as keypresses. The fan runs one step faster with one press of the "speed up" key, and slower with a press of the "speed down" key. Pressing the "timer" key adds an hour to the fan's timer, and pressing the "off" key stops the fan and resets the timer. Fans can have up to 10 speed levels and can run on a timer for up to 12 hours.

The fan API status update, which is sent after every API command, provides vital information about safety interlock status, current speed, damper operation status, and time remaining on the timer. However, timer and speed information don't behave in a way you might expect. If the fan is off, for example, a rapid series of 5 keypresses will start the fan, but the fan will report a speed of zero. After a period of time, the fan will speed up and suddenly report a speed of 5. The same behavior happens with the timer: requests will be buffered but the return status message won't immediately reflect reality.

The app solves this problem using AsyncThrowingStreams that implement a system of delays and checks that prevent runaway adjustments without compromising speed. It would be easy, for example, to build in 30 second delays between keypresses to guarantee accurate feedback from the fan, but completing an adjustment would take far too long and frustrate the user.

Here's how this looks at the call site. the setSpeedAsync function returns AsyncThrowingStream<FanCharacteristics, Error>:

    func setFan(toSpeed finalTarget: Int) async {
        do {
            for try await char in motor.setSpeedAsync(to: finalTarget) {
                guard !Task.isCancelled else { return }
                _fanCharacteristics.send(char)
            }
        } catch {
            Log.fan(id).error("error setting speed \(error.localizedDescription)")
        }
    }

This works well because each time the adjustment routine receives a response from the fan, the fanCharacteristics property gets updated, which means we can keep the UI up to date with what the fan is telling us without waiting for the adjustment to complete. When adjusting speed, for example, the fan reports actual speed as the adjustment proceeds. Those actual speeds are reflected on the segmented controller, allowing the user to see adjustment progress. Here's the routine itself:

    func setSpeedAsync(to target: Int) -> AsyncThrowingStream<FanCharacteristics, Error> {
        return AsyncThrowingStream<FanCharacteristics, Error> { continuation in
            Task {
                let getter = FanStatusLoader(addr: ipAddr) //the getter is a simple async network call to the fan that returns the fan status
                var chars: FanCharacteristics
                chars = try await getter.loadResultsAsync(action: .refresh) //get chars to start
                continuation.yield( chars )//send chars back to fan model
                guard chars.speed != target else { continuation.finish() ; return } // preliminary check to see if we're already at target
                for _ in (0..<12) { //try 12 times to reach target
                    var preAdjustSpeed = chars.speed // take note of speed before adjustment
                    chars = try await getter.loadResultsAsync(action: target == 0 ? .off : target > chars.speed ? .faster : .slower) //make a speed adjustment
                    continuation.yield(chars) //send new chars to fan model
                    guard chars.speed != target else { continuation.finish() ; return } //finish if we hit the target speed
                    for _ in (0..<3) { //loop to wait when fan is unresponsive. Will send .refresh at 4 second intervals and see if the fan speed changes. If it does, break out of the loop. If not, try again for up to 3 times. Note that unresponsive fan behavior is expected, and routinely happens when the fan starts.
                        guard preAdjustSpeed == chars.speed else { break } //check if fan is responsive. If so, break out of the unresponsive wait loop
                        try await Task.sleep(nanoseconds: UInt64(4.0 * 1_000_000_000)) //wait for 4 seconds
                        preAdjustSpeed = chars.speed // take note of the speed before getting a refresh. Note we should have a pending adjustment at this point.
                        chars = try await getter.loadResultsAsync(action: .refresh) //check the chars
                        continuation.yield (chars) // send new chars to model
                    } //end unresponsive loop
                    try await Task.sleep(nanoseconds: UInt64(1.0 * 1_000_000_000)) //wait between adjustment attempts to avoid swamping the fan.
                } //end of adjust loop
                continuation.finish(throwing: AdjustmentError.fanNotResponsive )//if successful, function will exit out of the function. If not, we will hit this statement after 12 tries.
            }
        }
    }

I've written this routine using simple loops with Timers (very ugly), Combine (it worked but was hard to reason about), and even Operations Queues (again, hard to reason about). Async makes the problem far easier. The biggest challenge was figuring out how to return fan status mid-adjustment, which was nicely solved using AsyncStream.