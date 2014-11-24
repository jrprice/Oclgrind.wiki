## Creating Plugins

Oclgrind provides a simple plugin interface that allows third-party developers to extend its functionality. This interface allows a plugin to be notified when various events occur within the simulator, such as an instruction being executed, memory being accessed, or work-group synchronisation constructs occurring.

To create a plugin, simply extend the `oclgrind::Plugin` class, and override any of the virtual callback functions that you wish to handle.

The following callback functions are available to override:

    virtual void instructionExecuted(const WorkItem *workItem,
                                     const llvm::Instruction *instruction,
                                     const TypedValue& result){}
    virtual void kernelBegin(KernelInvocation *kernelInvocation){}
    virtual void kernelEnd(KernelInvocation *kernelInvocation){}
    virtual void log(MessageType type, const char *message){}
    virtual void memoryAllocated(const Memory *memory, size_t address,
                                 size_t size){}
    virtual void memoryAtomic(const Memory *memory, size_t address,
                              size_t size){}
    virtual void memoryDeallocated(const Memory *memory, size_t address){}
    virtual void memoryLoad(const Memory *memory, size_t address, size_t size){}
    virtual void memoryStore(const Memory *memory, size_t address, size_t size,
                             const uint8_t *storeData){}
    virtual void workGroupBarrier(const WorkGroup *workGroup, uint32_t flags){}
    virtual void workGroupComplete(const WorkGroup *workGroup){}
    virtual void workItemComplete(const WorkItem *workItem){}


Here is complete example plugin that simply prints out each instruction that is executed, and the work-item responsible:

    #include "oclgrind/Context.h"
    #include "oclgrind/Plugin.h"
    #include "oclgrind/WorkItem.h"

    class InstPrinter : public oclgrind::Plugin
    {
    public:
      InstPrinter(const oclgrind::Context *context) : oclgrind::Plugin(context){};
      void instructionExecuted(const oclgrind::WorkItem *workItem,
                               const llvm::Instruction *instruction,
                               const oclgrind::TypedValue& result)
      {
        std::cout << "Work-Item " << workItem->getGlobalID() << ": ";
        oclgrind::dumpInstruction(std::cout, instruction);
        std::cout << std::endl;
      }
    };

    extern "C"
    {
      void initializePlugins(oclgrind::Context *context)
      {
        context->registerPlugin(new InstPrinter(context));
      }
    }

Additional example plugins can be found in `src/plugins/` (note that these plugins are compiled into Oclgrind and do not have dynamic plugin loading points).